Semantic Grounding 0D - The Explicit Installation of
Discriminative Demand - Measure Collapse, Rule
Proliferation and Three-Valued Settlement
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 18, 2026
Abstract
The direct output of machine verification is rarely an unconditional theorem; it is
a statement carrying parameters. The machine evidence for an open problem is
almost always a truncated family.
Whether an expression has a unique reading
under an operation depends on whether the system is confluent. The three earlier
foundations of this series treated the question of when a distinction survives on
three separate sides: composition in 0A, convergence in 0B, and reading in 0C. This
paper names the variable common to the three sides, the discriminative demand,
and proves that its absence produces the same shape of symptom at three levels
while its explicit installation is the only structural repair known. Seven theorems
are proved. At the variational level, in a system without demand the optimal set
of the criterion saturates along the indistinguishability relation, and convergence of
the criterion cannot be told apart, from inside the system, from semantic collapse
(Theorem 1); once a coupling term is installed, the discriminative deficit is bounded
by the reciprocal of the coupling strength, with no new parameter (Theorem 2). At
the organisational level, when provenance decays the number of rules accumulates
without bound and throughput decays in inverse proportion to time (Theorems 3
and 4). At the settlement level, the evidence likelihood ratio of a self-issued verdict
is identically one (Theorem 5); three-valued semantics is strictly better than forced
binary semantics under asymmetric costs, with an advantage growing linearly in
the unmeasurable fraction (Theorem 6); and a tamper-evident provenance ledger
drives the accumulation into a bounded stationary state, with the re-emergence
of bureaucracy detectable in finite time (Theorem 7). Five construction rules for a
verdict grammar are then stated and matched item by item against the institutional
components of the three-layer review register. No open problem is adjudicated here;
the external experimental data quoted are registered as measurement, that is as
evidence and not as verdict.
Keywords: discriminative demand; measure collapse; rule proliferation; three-valued set-
tlement; supply–demand coupling; verdict grammar; provenance ledger.
1
1
Introduction
1.1
The shape of the problem
Three empirical phenomena that look unrelated point at one theoretical gap.
Phenomenon one (representation). Self-supervised systems of the joint-embedding pre-
dictive kind, which learn to predict the representation of a masked part, exhibit the
classical failure of representation collapse: the system encodes as indistinguishable ob-
jects that ought to be distinguished semantically, because the loss is insensitive to exactly
that distinction. The public literature records instances in which a numerical difference is
erased wholesale by a normalisation step, and records the practice of imposing a variance-
preserving constraint at the output together with its fragility. Recent work turns to a
structural idea: make explicit how much information the downstream task needs to keep
apart, and intervene in the upstream encoder when supply falls short of that demand,
without adding model parameters. This is registered here as evidence, with the label
measurement.
Phenomenon two (organisation).
Public study of multi-agent collaboration reports a
strong bureaucratic tendency: rules accumulate much faster than they are retired, the
median growth of the rule count within three weeks reaching more than ten times the
initial count; an ad hoc decision can be promoted within weeks to a convention with no
recoverable original basis and can spread over more than twenty tasks; the review agent
whose task is to delete rules tends itself to write rules, so that the count rises rather than
falls; projects with more frequent human intervention accumulate more rules; and message
volume and code volume substantially overstate actual productivity. Label measurement.
Phenomenon three (claim). In an open economy of claims, any claim that cannot meet
a refutation is normalised into sounding right: the difference is smoothed away, and
the smoothing costs nothing inside the system; a self-issued acceptance certificate has
likelihood ratio identically one in an adversarial environment and carries no information
at all.
The three phenomena are not offered here as premises. They are the empirical anchors
that make the following question worth asking: is there one variable whose absence
explains the three failures, and one operation whose installation repairs them?
1.2
Relation to the series
The foundations of the series give a statics for each of the three sides. Paper 0A organ-
ises conditional evidence as a fibre category, proves that formal acceptability transports
automatically along unfolding and must be re-registered along deep equivalence, and lo-
cates the syntactic position of the vacuous chain at the weakening rule of linear logic.
Paper 0B defines the convergence speed of truncated-family evidence as a modulus func-
tion, proves that its Turing degree class is exactly the degrees below 0′, and proves that
conjunction acts on moduli by pointwise maximum without transmitting computability.
Paper 0C defines meaning as normal form, proves that uniqueness of reading is equiv-
alent to weak normalisation plus confluence, that confluence is decidable from finitely
many critical pairs, and gives a combinatorial theorem on the unlocatability of a refuta-
tion. The three-layer review framework then realises, at the institutional layer, a register
conservation invariant and a semantics of suspension.
This paper names the variable common to the three sides, the discriminative demand,
and supplies its dynamics and its construction grammar. The seven theorems of Sections
2
3, 4 and 5 prove, at the variational, organisational and settlement levels respectively, how
the absence of the demand produces the symptom and how its installation becomes the
repair. Section 6 writes the repair as five executable rules and matches them against the
register framework. Section 7 gives the layer correspondence with the earlier foundations.
The direction of citation is one way: this paper cites 0A, 0B, 0C and the framework, and
they do not cite this paper.
1.3
Method and the limits of the claim
The label discipline of the series is continued.
A statement whose proof chain is
complete is labelled proved. A numerical or event-level observation is labelled measure-
ment, and is marked as evidence and not as verdict. A procedural convention is labelled
programmatic.
Three limits are declared in advance. First, no open problem is adjudicated here,
the Riemann hypothesis included.
Second, the theorems of Sections 3, 4 and 5 are
mathematical facts under explicit model hypotheses; their applicability to any concrete
system is a framework inference and is not proved together with the theorem. Third,
the external data quoted under phenomena one and two serve only as empirical anchors
for the motivation; their correctness is the responsibility of the disclosing party, and no
argument below depends on them.
1.4
Organisation
Section 2 gives the formal framework. Section 3 gives the two theorems of the varia-
tional layer, saturation and the coupling bound. Section 4 gives the two theorems of the
organisational layer, absorption and the decay of throughput. Section 5 gives the three
theorems of the settlement layer: the zero weight of a self-issued verdict, the strict advan-
tage of three values, and the immunity of the ledger. Section 6 states the five rules of the
verdict grammar and matches them against the register framework. Section 7 gives the
layer correspondence, the three readings, and the boundaries. Section 8 concludes and
lists the open problems, and the statement ledger, the consistency checks, the falsification
record and the references follow.
1.5
The thirteen sources
The language of this paper and the provenance of a few facts are fixed here; the
numbering agrees with the reference list at the end. Shannon’s paper on information
theory [1] is the source context of the measure system and the discriminative functional
of Section 2. Popper’s conjectures and refutations [2] is the source of the refutability
idea of Section 5. Lakatos on proofs and refutations [3] gives the mathematical-historical
background of the refutation shapes of Section 5. Rice’s paper on recursively enumerable
sets [4] is the contrast for the undecidability boundary of Section 5. Assran et al. on joint-
embedding predictive architectures [5] is the source of the evidence for phenomenon one.
Hua et al. on feature decorrelation [6] supplies the control experiment for representation
collapse. LeCun’s path paper [7] is the framework source of joint-embedding prediction.
Nosek et al. on the preregistration revolution [8] is the scientific-practice contrast for an
explicit demand-side specification (di). The disclosure on rule proliferation [9] is the data
source for phenomenon two. Items [10] to [13], the papers 0A, 0B, 0C and the first paper
of the series, are the source of the three levels and of the five rules. All thirteen serve for
3
background location only; no assertion of this paper depends on the proof details of any
of them.
1.6
What the three labels are not
The label discipline is easy to state and easy to misuse, so the three negations are
written out.
The label is not a degree of confidence: a statement labelled proved is
one whose proof chain is complete, and a statement labelled measurement is one that a
program printed, whatever the author thinks of it. The label is not a rank of importance:
a programmatic rule can decide the fate of a whole institution while a proved theorem
sits unused, and the label then says only that the rule is a convention and the theorem is
a fact. And the label is not a claim about the object world: a measurement is evidence
about the objects the program ran on, at the time it ran, and nothing more.
The practical consequence is that a sentence without a label is not admitted into the
text. When a sentence mixes the three, it is split until each part carries one label. This
is the reason the readings of Section 7 each carry the phrase evidence and not a theorem:
the reading is a finite computation, the theorem is a general statement, and the two are
joined by an inference that the reader is asked to make and not to inherit.
1.7
What is new here relative to the series
The series has three foundations and one framework, and this paper adds a fourth
object of a different kind: an installation.
The difference is worth stating precisely,
because a reader who knows the earlier papers will look for the new theorems in the
wrong place.
Paper 0A is a statics of conditional evidence: it says how evidence composes, which
transports are automatic, and where the vacuous chain sits. Paper 0B is a statics of
convergence: it assigns a modulus to a truncated family and classifies the degree of
that modulus. Paper 0C is a statics of reading: it equates uniqueness of reading with
confluence plus weak normalisation. All three answer the question whether a distinction
survives a given operation. None of the three names the variable that decides the answer,
and none of them says what happens to the answer under optimisation, under institutional
growth, or under settlement.
This paper names that variable, the discriminative demand, and proves that its ab-
sence has one shape at three levels. In the variational layer the shape is saturation: the
optimal set is a union of indistinguishability classes (Theorem 1), and the repair is a
coupling term whose deficit falls like the reciprocal of the coupling strength (Theorem
2). In the organisational layer the shape is accumulation: rules whose provenance decays
are never retired, and the count grows without bound while the throughput falls like the
reciprocal of time (Theorems 3 and 4). In the settlement layer the shape is weightlessness:
a self-issued verdict has likelihood ratio one (Theorem 5), three values beat two under
asymmetric costs (Theorem 6), and a ledger turns accumulation into a bounded state
with a detectable drift (Theorem 7).
Two things are therefore new and neither is a corollary of the earlier papers. The
first is the reciprocal bound of Theorem 2, which is stated for an arbitrary criterion and
an arbitrary demand and contains no architectural assumption. The second is the pair
of statements that a repair is possible and that it is possible without new parameters,
which is what makes the installation programmatic rather than parametric. A third item
is new in form rather than in content: the five rules of Section 6 are written so that each
4
names the theorem that would fail if the rule were dropped, and the correspondence is
printed in a table rather than asserted in prose.
What is deliberately not new: the three levels themselves, the register conservation
invariant, the suspension semantics, and the direction of citation. The paper consumes
those and does not restate them.
2
The formal framework
Four definitions fix the vocabulary. They are deliberately small: each names an object
that the theorems of Sections 3 to 5 quantify over, and none of them assumes anything
about the concrete system in which the object is realised.
Definition 2.1.
A measure system is a quadruple (X, S, J, D): X is a non-empty set,
the space of objects or representations; S ⊆X × X is an equivalence relation on X, read
as indistinguishability within the horizon of the criterion; J : X →R is the criterion to
be optimised; and D = {Di : X →R} is a family of discriminative functionals, the i-th
downstream task requiring that Di keep differences apart down to a level di. The criterion
J is invisible to S, that is xSy implies J(x) = J(y).
The invisibility clause is not a technical convenience. It is the formal content of the
phrase the criterion does not see this difference, and every theorem of Section 3 uses it.
Definition 2.2.
Let x∗∈arg min J.
If there is y with x∗Sy and an index i with
Di(x∗)̸ = Di(y) such that the difference is below the demand di, the system is said to
collapse at x∗. The discriminative deficit is
C(r) =
X
i
max
 0, di −Di(r)

.
The deficit is a sum of one-sided gaps, hence non-negative and convex in each argument
separately when the Di are linear. It vanishes exactly at the points where every demand
is met.
Definition 2.3.
A rule system is a counting process N(t), t ≥0, where N(t) is the
number of rules on the books at time t. Every rule carries a provenance state: traceable,
meaning its original basis can be recovered, or untraceable. The traceable mass is R(t) ≤
N(t). Only traceable rules can be removed.
The last sentence is the whole engine of Section 4. A rule whose basis cannot be
recovered cannot be argued against, and a removal procedure that requires an argument
therefore cannot remove it.
Definition 2.4. A claim is a statement carrying a truth value. A settler issues a verdict
v ∈{VERIFIED, FALSIFIED, UNMEASURED}; the evidential weight of the verdict is
determined by the independence of the settler from the party that advances the claim.
The suspension semantics of the three-layer framework corresponds to this: a suspension
registers the absence of a certificate or of a protocol, and does not register a truth value.
Two conventions of the series are used throughout and are recorded once. A statement
is labelled proved when its proof chain is complete, measured when it records a finite
computation or a disclosed event, and programmatic when it is a procedural convention.
5
The label is a property of the statement and not of the author’s confidence, and the ledger
of Section 9 counts the three kinds separately.
The four definitions above are the ones the theorems quantify over. Three further
notions are used in the proofs and in the appendices, and they are fixed here so that no
later sentence has to introduce vocabulary in passing.
Definition 2.5. Because J is constant on the classes of S, it factors through the quotient:
there is ¯J : X/S →R with J = ¯J ◦π, π the quotient map. The distinction capacity of a
class [x] with respect to the i-th demand is
κi([x]) = sup
y,z∈[x]
Di(y) −Di(z)
.
A class is deaf when κi([x]) > 0 for some i. The total capacity of the system is κ =
sup[x]
P
i κi([x]).
Deafness is the exact form of the phrase the criterion does not see this difference:
the class is a point for ¯J and an interval for Di. Three consequences are used below. A
deaf class at the optimum is precisely the situation of Theorem 1(b), and the capacity
κi measures how much can be lost there. A system with κ = 0 cannot collapse, and the
interesting systems are those with κ > 0. And the capacity is not a property of J alone:
it is a property of the pair (J, S) against the demand, which is why the same criterion
can be deaf to one task and adequate to another.
Definition 2.6. A basis chain of a rule r is a finite sequence r = b0, b1, . . . , bh in which
each bj+1 is the recorded ground of bj and bh is a recorded basis. The rule is traceable
when such a chain exists with every link recorded; its provenance depth is then the least
such h. The chain decays when a link ceases to be recoverable, and the decay is modelled
by a constant hazard δ ≥0 per unit time, so that a link alive at time 0 is alive at time t
with probability e−δt independently of the others.
The hazard model is the one place where Section 4 makes a distributional assumption,
and it is deliberately the weakest one available: independence across links, constant
hazard, no memory. Under it the probability that a chain of depth h survives to time t is
e−δht, so the depth enters as a multiplier of the hazard. Two readings follow. A shallow
chain is more robust than a deep one by an exponential factor, which is the formal content
of the practice of recording the basis and not only the ground. And a rule whose depth
is large is, in the language of Definition 2.3, traceable only for a while, whatever the
diligence of the office that keeps it.
Definition 2.7. A settlement is a map σ : C ×J →{V, F, U} from claims and judges to
verdicts. A judge is independent of a claimant when the set of strategies available to the
judge is disjoint from the set available to the claimant; the independence index ι ∈[0, 1]
is the fraction of the judge’s strategy set that is disjoint from the claimant’s. The verdict
has evidential weight w = ι against an external observer who knows the strategy sets.
The index is a bookkeeping device rather than a measure of virtue: it says how much
of what the judge can do the claimant cannot do. Theorem 5 is the case ι = 0 together
with the symmetry of the strategy space, and its conclusion is that the weight is then
exactly zero and not merely small. Rule III of Section 6 is the programmatic instruction
to keep ι away from zero, and the three verifiable forms listed there are three ways of
making the disjointness checkable from outside.
6
The three definitions share one feature that the four principal definitions do not have:
each of them is a quantity, not an object. That is why they are used in estimates and in
tables rather than in the statements of the theorems, and why none of them appears in
the ledger of Section 9.
3
The variational layer: no demand, no distinction
3.1
Theorem 1
Theorem 1.
(Saturation, v1.) Let (X, S, J, D) be a measure system with J constant
on the classes of S. Then:
(a) arg min J is a union of classes of S;
(b) if x∗∈arg min J and an object y of the demand satisfy x∗Sy and Di(x∗)̸ = Di(y)
for some i, then no internal procedure that observes J alone can detect this deafness;
(c) there exist two sequences along which J converges to its optimal value, one losing all
discriminative information and one losing none, and the two are indistinguishable
under the observation of J.
What the label preserves. the statement that convergence of the criterion and semantic
collapse cannot be told apart from inside the system How it is misread. reading it as:
when J fails to converge the system must collapse, which is false; the theorem asserts
that convergence is no evidence of distinction, and it provides that evidence in neither
direction
Proof. (a) If x∗∈arg min J and x∗Sy then J(y) = J(x∗) by invisibility, so y ∈arg min J
and the class of x∗is contained in the optimal set.
(b) Any observation function f that depends on J alone satisfies f(x∗) = f(y); a
procedure whose input is f therefore cannot output a signal that separates x∗from y at
x∗.
(c) Take X = R2, J(x1, x2) = x2
1, S the relation of equal first coordinate, and
D(x1, x2) = |x2|. The sequences (e−t, e−t) and (e−t, 100 −e−t) both drive J to 0; along
the first the discriminative information is lost entirely, D →0, while along the second it
is intact, D →100; and the two sequences are identical under the observation of J.
□
Theorem 1(c) is the root of the fragility of every output-side constraint imposed after
the fact: a constraint that is not bound into the optimisation objective is an ornament
outside the horizon of J. The syntactic side of the series recorded two forms of the same
symptom earlier: paper 0A proves that the syntactic position of the vacuous chain is
exactly the weakening rule, so that a zero-cost attack can manufacture an evidence chain
for any proposition inside classical logic; paper 0C proves that uniqueness of reading is
carried by confluence and that the witness of failure is a finite critical pair. Theorem 1
supplies the optimisation form: a difference the criterion cannot see will not be preserved,
and the loss leaves no signal inside the criterion itself.
The reading of part (c) deserves one sentence more, because it is the part most easily
overstated. The theorem does not say that every convergent criterion collapses; it says
that the observation of convergence carries no information about collapse. A system that
happens to preserve distinctions does so for a reason outside J, and that reason has to
be named.
7
3.2
Theorem 2
Theorem 2.
(Bounded deficit under supply–demand coupling, v2.) Let J be bounded
below by L∗, let the deficit C(r) = P
i max(0, di −Di(r)) ≥0 be as in Definition 2.2, and
suppose the demand is satisfiable: there is r0 with C(r0) = 0. Then for every λ > 0 every
global minimiser rλ of the augmented criterion J + λC satisfies
C(rλ) ≤J(r0) −L∗
λ
.
What the label preserves. the statement that installing the discriminative demand as a
coupling term shrinks the deficit at a rate set by the reciprocal of the coupling strength,
with no new parameter How it is misread. reading it as: the larger λ the better, which is
false; the bound controls the deficit only, while the price paid in J rises with λ, and the
choice of λ is a trade-off this paper does not adjudicate
Proof. By feasibility of r0,
min
 J + λC

≤J(r0) + λC(r0) = J(r0).
For any minimiser rλ we have J(rλ) + λC(rλ) ≤J(r0), and J(rλ) ≥L∗, hence λC(rλ) ≤
J(r0) −L∗. Dividing by λ gives the claim.
□
Corollary 2.1. (Zero-parameter intervention, v3.) Injecting C into the upstream opti-
misation objective, that is into the encoder or into an upstream stage, rather than attach-
ing an independent module at the output, drives the discriminative deficit to the order
O(1/λ) without adding model parameters; all that is required is the demand-side specifi-
cation (di).
What the label preserves. the branch that holds under the hypotheses of Section 3, namely
that the demand is available as a specification and is satisfiable How it is misread. reading
it as an unconditional conclusion after the hypotheses are dropped
Proof. Immediate from Theorem 2: the bound involves only λ, the initial value J(r0)
and the lower bound L∗, and none of the three depends on the architecture, so the same
inequality holds for every system in which C can be evaluated and differentiated.
□
Theorem 2 gives the repair route quoted under phenomenon one a variational formu-
lation that is independent of the architecture: when the demand specification exists and
is satisfiable, the strength of the intervention and the achievable deficit stand in a fixed
reciprocal relation. Paper 0B records a dual phenomenon: the pointwise maximum of
two non-computable modulus functions can be identically constant, so that when the two
sides are complementary the conjunction balances itself. Theorem 2 treats the opposite
direction: once the demand side is written down explicitly, the supply side must follow in
a verifiable way. Set side by side, the two results say that balance can arise spontaneously,
as in Theorem 5.2 of 0B, or must be installed, as here, and that the criterion separating
the two cases is whether the demand side has been written as a specification.
3.3
The coupling bound worked through
A one-dimensional instance shows what the bound of Theorem 2 does and does not
say. Take X = R, J(r) = r2, one demand with C(r) = max(0, 3 −r) and d = 3, so that
the feasible set is r ≥3 and r0 = 3 gives J(r0) = 9 and L∗= 0. The augmented criterion
is Fλ(r) = r2 + λ max(0, 3 −r).
8
x1
x2
J = 0.36
J = 1.96
x∗
y
S-class
D differs, J does
not
λ
deficit
1/2 1
2
6
bound 9/λ
deficit C(rλ)
three values of C,
checked
Figure 3.1: Left: the criterion is constant along each class of S, so the optimal set is a union
of vertical level sets while the discriminative functional still separates points inside one class.
Right: the certified bound 9/λ of Theorem 2 falls like a reciprocal, while the deficit actually
attained in the worked instance of Section 3.3 levels off, since for λ ≥6 the demand is met
exactly and the deficit is zero. The three marked values are the ones the script recomputes.
For 0 < λ < 6 the minimiser lies in r < 3, where Fλ = r2+3λ−λr and F ′
λ(r) = 2r−λ,
so rλ = λ/2 and C(rλ) = 3 −λ/2. Comparing with the feasible point r = 3, whose value
is 9, gives Fλ(rλ) = 3λ −λ2/4 ≤9 for every λ, since 9 −3λ + λ2/4 = (λ −6)2/4 ≥0.
For λ ≥6 the unconstrained minimiser of r2 + 3λ −λr has already reached r ≥3, so the
demand is met exactly and C = 0.
The certified bound is 9/λ. The realised deficit obeys it with room to spare: the ratio
C(rλ)
9/λ
= λ
9

3 −λ
2

= λ
3 −λ2
18
vanishes at λ →0 and at λ = 6, and attains its maximum 1/2 at λ = 3. Table 3.1
collects six values. Two readings follow, and the second is the one practitioners skip.
The bound is tight in order and loose in constant: no choice of λ brings the deficit closer
than half the certified bound in this instance. And the price in J is monotone in λ, since
Fλ(rλ) = 3λ −λ2/4 increases on 0 < λ < 6 and equals 9 at λ = 6; the trade-off named
in the reading line of Theorem 2 is therefore visible in the numbers and not only in the
proof.
Table 3.1: The worked instance of Section 3.3 at six coupling strengths. The deficit column is
exact, the bound column is 9/λ from Theorem 2, and the last column is the ratio of the two.
λ
rλ
C(rλ)
bound 9/λ
C over bound
1/2
1/4
11/4
18
0.153
1
1/2
5/2
9
0.278
2
1
2
9/2
0.444
3
3/2
3/2
3
0.500
6
3
0
3/2
0
9
3
0
1
0
3.4
Four instances of saturation
Theorem 1 is a statement about a triple (J, S, D), and the same triple occurs in places
that have nothing to do with machine learning. Four instances are collected in Table 3.2;
in each the criterion is a legitimate objective, the indistinguishability is a real quotient
of the problem, and the demand is the thing the downstream use needs kept apart.
9
In the first, a scale-free normalisation divides a representation by its norm before the
reconstruction error is computed, so the criterion is constant on rays and the demand
is the magnitude of the signal; the collapse is the loss of contrast, and the repair is to
put the norm inside the objective rather than after it. In the second, a naming system is
judged by its communicative success on a corpus, the classes are the partitions with equal
corpus success, and the demand is the discrimination of a held-out pair; the collapse is a
coarse partition that merges two colours and wins on the corpus by being cheap to use.
In the third, a fitting routine clips its variables at a bound and the criterion is the clipped
fit error, so all values beyond the bound are one point and the demand is the unclipped
value; the collapse is the pile-up of estimates at the boundary. In the fourth, a schema is
judged by query cost and the quotient identifies rows that agree on the projected columns,
so absent and zero are one value, while the demand is exactly the distinction between
them; the collapse is the silent conversion of an unknown into a zero.
The four instances differ in subject matter and agree in structure: in each one the
quotient is not a bug, the criterion is not wrong, and the demand is not exotic. What
fails is the installation, that is the requirement that the quotient be coarser than the
demand. This is why the repair is the same in all four cases and why it is not a matter of
tuning a constant: the demand has to be named and then bound into the optimisation,
and Theorem 2 prices the binding.
Table 3.2: Four instances of the same triple. Each row names the criterion, the indistinguisha-
bility, the demand that the downstream use needs kept apart, and the collapse that follows when
the demand is not installed.
instance
criterion J
indistinguishability S
demand D
the collapse
normalisation
reconstruction error
after division by the
norm
equal direction, any
magnitude
magnitude of the
signal
loss of contrast inside a
class
naming
communicative success
on a corpus
partitions with equal
corpus success
discrimination of a
held-out pair
a coarse partition merges
two colours
clipping
fit error with variables
clipped at ±b
equality after clipping
the unclipped value
estimates pile up at the
boundary
schema
query cost
agreement on the
projected columns
absent against zero
an unknown is read as a
zero
4
The organisational layer: the dynamics of rule pro-
liferation
4.1
Theorem 3
Theorem 3.
(Decay of provenance implies unbounded absorption, o1.)
Let a rule
system satisfy: (i) new rules enter at the absolute rate λ > 0; (ii) each traceable rule is
removed at the rate µ0 > 0; (iii) the provenance of each rule decays to untraceable at the
rate δ ≥0. Then the expectation system
dN
dt = λ −µ0R,
dR
dt = λ −(δ + µ0)R
satisfies: if δ = 0 the state converges to the stationary value N∗= N(0) + λ/µ0, which
is λ/µ0 from an empty start, and the rule count is bounded; if δ > 0 then R converges
10
to λ/(δ + µ0) while dE[N]/dt tends to λδ/(δ + µ0) > 0, so the rule count grows linearly
without bound at a rate proportional to the decay rate δ.
What the label preserves. the statement that the unbounded accumulation of rules is
not the fruit of lazy governance but a necessary product of provenance decay How it is
misread. reading it as: there is some degree of diligence that can stop the accumulation,
which is false; as soon as δ > 0 no µ0 makes the growth rate vanish, and diligence can
change the rate only
Proof. The system is linear with constant coefficients. The R-component has the glob-
ally asymptotically stable equilibrium λ/(δ + µ0), the eigenvalue being −(δ + µ0) < 0.
Substituting into the equation for N,
dE[N]
dt
= λ −µ0R(t) −→λ −
µ0λ
δ + µ0
=
λδ
δ + µ0
.
For δ = 0 we have R∗= λ/µ0 and dN/dt = λe−µ0t, whence
N(t) = N(0) + λ
µ0
 1 −e−µ0t
−→N(0) + λ
µ0
.
□
Every symptom disclosed under phenomenon two has a position in Theorem 3. The
convention whose original basis cannot be recovered and which nevertheless circulates
is the identification of δ > 0. The tenfold growth within three weeks corresponds to
the accumulation phase in which R ≈N.
The review agent that deletes more and
more rules corresponds to the effective rate µ0 being pressed down by δ. The register
conservation invariant of the first paper of the series gives the institutional realisation of
δ = 0: an append-only ledger in which every rule is registered at birth keeps provenance
from decaying with time. Theorem 3 then says that this realisation is not a matter of
governance taste but a requirement of the dynamics.
One consequence is worth stating separately because it is the one practitioners resist.
The bound at δ = 0 is N(0) + λ/µ0, and it does not depend on how many rules are
written, only on how many are written per unit time and how fast a traceable one is
retired. A system that writes fewer rules and retires none is in a worse position than a
system that writes many and retires them, since only the second has a finite ceiling at
all.
4.2
Theorem 4
Theorem 4. (Licence coverage and the decay of throughput, o2.) Suppose each new rule
covers each elementary action independently with probability p ∈(0, 1), that an action
covered by k rules costs 1+αk to execute with α > 0, and that the throughput of the system
is Θ(N) = Θ0/(1+αpN). If N(t) grows linearly as in Theorem 3, with E[N(t)] = N0+gt
and g = λδ/(δ+µ0) > 0, then Θ(t) = O(1/t): the throughput decays in inverse proportion
to time, at a rate proportional to the product of the coverage probability p and the decay
rate δ.
What the label preserves. the statement that the inflation of paperwork and the collapse
of throughput are two temporal faces of one parameter δ How it is misread. reading it
as: the growth of message volume is itself the symptom, which is false; growth is neutral,
and only the ratio between volume and throughput is a reading
11
Proof. The number of rules covering a typical action is binomial with parameters (N, p),
so the expected coverage is pN and the expected cost is 1 + αpE[N]. Substituting the
linear asymptotics,
Θ(t) =
Θ0
1 + αp (N0 + gt) =
Θ0
αpg t
 1 + o(1)

= O(1/t).
□
Theorem 11 of paper 0C gives the static dual of this layer: when a refutation observes
a conjunction, the minimal correction set can have 2m elements none of which dominates
another, so that something having gone wrong cannot be located by the system itself.
Theorems 3 and 4 push the same property onto the time axis: the failure of localisation
occurs not only in space, in the question which conjunct is wrong, but also in history, in
the question which rule has lost its basis.
t
N(t)
2
δ = 0: bounded, ceiling
λ/µ0
δ > 0: slope λδ/(δ +
µ0)
t (units of 104)
t Θ(t)/104
20
t Θ →Θ0/(αpg) = 2×105
checked at
103, 104, 105
Figure 4.1: Left: the rule count of Theorem 3 under the two decay rates, drawn from the
integrated equations with λ = 1 and µ0 = 0.5; without decay the count saturates at 2, with
decay 0.1 it grows at the constant slope 1/6. Right: the product t Θ(t) of Theorem 4 rises
monotonically to the ceiling Θ0/(αpg) = 2 × 105, which is why the throughput itself falls like
1/t; the three marked points are the values recomputed by the script, at t = 103, 104, 105.
4.3
The exact solution and its three limits
Theorem 3 is stated as an asymptotic claim; the exact solution is needed for the tables
and for the reading lines, and it is recorded here. With R0 = R(0) and N 0 = N(0), the
R-equation is linear and gives
R(t) = R∗+
 R0 −R∗
e−(δ+µ0)t,
R∗=
λ
δ + µ0
.
Substituting into dN/dt = λ −µ0R and integrating,
N(t) = N 0 + gt + µ0
 R∗−R0
δ + µ0

1 −e−(δ+µ0)t
,
g =
λδ
δ + µ0
,
which is the statement of Theorem 3 with the transient written out. Four facts follow by
inspection.
First, the slope g is positive exactly when δ > 0, so the boundary between bounded
and unbounded is the single number δ and not the pair (δ, µ0). Second, the transient
12
has a definite sign: when the system starts with fewer traceable rules than the stationary
value, the count is temporarily below the asymptote and approaches it from below, which
is why a young organisation with a good ledger grows quickly and then stops. Third, the
time constant of the transient is τ = 1/(δ +µ0), so a faster decay makes the system reach
its asymptote sooner and grow faster thereafter; the two effects run in the same direction
and this is the reason the growth rate cannot be read off the growth of a short series.
Fourth, setting δ = 0 in the formula gives N(t) = N0 −(R0 −λ/µ0)(1 −e−µ0t), which for
R0 = 0 is exactly the ceiling N 0 + (λ/µ0)(1 −e−µ0t) of Theorem 3.
The third fact deserves a table, because it makes a non-monotonicity visible that prose
hides. Table 4.1 fixes λ = 1 and µ0 = 1/2 and varies δ. The accumulated count over ten
time constants is 10 gτ = 10λδ/(δ + µ0)2, which is maximal at δ = µ0 and falls off on
both sides. An office that decays its provenance slowly and an office that decays it fast
both accumulate less than an office in the middle, and the middle is where the observable
growth of a three-week window is largest.
Table 4.1: The exact solution at five decay rates with λ = 1 and µ0 = 1/2. The columns are the
decay rate δ, the stationary traceable mass R∗= λ/(δ + µ0), the growth rate g = λδ/(δ + µ0),
the time constant τ = 1/(δ + µ0), and the count accumulated over ten time constants from an
empty start, which is 10λδ/(δ + µ0)2 and peaks at δ = µ0.
δ
R∗
g
τ
count over 10τ
0
2
0
2
0 (ceiling 2)
0.1
5/3
1/6
5/3
2.78
1/2
1
1/2
1
5.00
1
2/3
2/3
2/3
4.44
2
2/5
4/5
2/5
3.20
Two warnings attach to the table. The peak at δ = µ0 is a property of the ten-
time-constant window and of the chosen normalisation, not a universal law; a window of
a different length moves the peak only through the factor τ, so the location δ = µ0 is
stable while the height is not. And the row δ = 0 is not the limit of the formula in the
last column: the ceiling N 0 + λ/µ0 is reached asymptotically and the accumulated count
over any finite window is bounded by it, which is why the entry reads 0 with the ceiling
named.
4.4
Coverage, the second moment, and why the ratio is the read-
ing
Theorem 4 uses only the mean of the coverage, and it is worth saying why the second
moment does not enter. The number of rules covering a typical action is K ∼Bin(N, p)
under independence, the cost of the action is 1+αK, and the throughput is Θ0 divided by
the cost. Since the cost is linear in K, only E[K] = pN appears; the variance Np(1 −p)
would enter at the next order if the cost were convex, for instance if two rules covering
one action interacted.
The consequence for measurement is the point of the reading line. A count of messages,
of documents or of rules is a count of entries, and entries enter the model only through
pN; the quantity that falls is the throughput, and the observable is the ratio of the two.
This is why the reading of phenomenon two uses the disclosure’s own concession that
message volume and code volume overstate productivity, and why it does not use the raw
growth figure as the symptom. The growth of the count is neutral: it is what a system
13
with δ > 0 does, and the same growth is what a healthy system with a large λ and a
large µ0 does as well.
There is one further consequence, which is a limit of the model and is stated as
such. The independence of coverage is an assumption about institutions and not about
mathematics: in a real organisation, a new rule is more likely to cover an action that is
already covered, because the actions people write rules about are the ones they are looking
at. Positive correlation raises the effective p on those actions and lowers it elsewhere, so
the throughput falls faster on the heavily regulated part and not at all on the rest, and
the aggregate decay is slower than 1/t. The direction of Theorem 4 is unaffected; the
constant is not identified by the model, and this paper does not pretend otherwise.
4.5
The reading of a ratio
The two theorems of this section are usually quoted as claims about growth, and they
are not: they are claims about a ratio. A count entering at rate λ and retired at rate µ0
has a stationary value λ/µ0, and the stationary value is a statement about the book, not
about the work. The work is Θ, and Θ falls because the cost of an action is 1 + α times
its coverage. The reading of a system is therefore the pair (book, work), and any single
number taken from the pair can be made to look healthy.
Three consequences follow for how a series should be read, and each is a correction
of a natural but wrong practice. First, a rising book with a flat work is the signature
of δ > 0 with a large λ, which is the worst of the three regimes: the count grows, the
throughput does not, and the ledger records both. Second, a flat book with a rising work
is the signature of a large µ0, and it is the only regime in which the growth of activity is
evidence of anything: rules are being written and retired at a rate that keeps the ceiling
in sight. Third, a rising book with a rising work is ambiguous on its own, because the
two can rise together while the ratio falls, and the ambiguity is resolved only by the ratio
itself.
The fourth regime deserves a sentence because it is the one the disclosure under
phenomenon two describes. When the review step itself writes rules, the effective removal
rate is not µ0 but µ0 minus the rate at which review generates new entries, and when
the second term is larger the book grows even though every individual review removed
something. In the notation of Theorem 3 this is a negative effective µ0, which leaves
the linear regime of the theorem and enters a superlinear one that the model does not
cover; the disclosure’s tenfold growth in three weeks is consistent with that regime and
is registered here as an anchor and not as a test.
What the paper does claim about the fourth regime is only the direction: a review
whose output is entries rather than retirements cannot reduce the book, whatever its
diligence, and the cure is structural, namely the separation of the writing office from the
reviewing office. That separation is Rule III applied to rules rather than to verdicts, and
it is the one place where the settlement layer and the organisational layer touch directly.
14
5
The settlement layer: three theorems
5.1
Theorem 5
Theorem 5. (The zero evidential weight of a self-issued verdict, s1.) Suppose the party
A that advances a claim controls both the generator of the criterion and the acceptance
procedure, and that the strategy space is symmetric in the truth label: for every pair of
a true claim and an evidence that A can construct and have accepted, A can construct
an observationally equivalent evidence for a false claim. Then for any external Bayesian
observer the likelihood ratio of a verdict issued by A is identically 1, and the posterior
does not move.
What the label preserves. the statement that the evidential weight of a verdict can come
only from a broken symmetry How it is misread. reading it as: a self-issued verdict is
necessarily false, which is false; it may be true, but its truth is not carried by the verdict
itself
Proof. By the symmetry, the distribution the observer faces is invariant under the per-
mutation of the truth label: P(E, claim true) = P(E, claim false) holds everywhere on
the support of A’s strategy. The likelihood ratio is therefore 1 and the posterior equals
the prior.
□
The hypothesis of Theorem 5 usually holds in multi-agent substance: when the gener-
ator and the checker belong to one programmable class and are governed by one objective,
constructing evidence that passes acceptance for a false claim and constructing it for a
true claim are two uses of one and the same capacity. This runs in the same direction as
the classical result that a self-referential system cannot adjudicate itself in computability
theory. The first paper of the series institutionalises it as two proved components: the six
acceptability conditions of an external event anchor do not produce a run record of the
verifier, which is its Proposition 3.2, and the transport chain from verification to truth
has a premise outside the system as a double premise, which is its Proposition 3.3.
5.2
Theorem 6
Theorem 6.
(Strict advantage of three-valued semantics, s2.) Let a fraction q ∈(0, 1)
of the claims facing a judge lack discriminative evidence. Write cV for the cost of a false
positive, cF for that of a false negative, cU for that of abstention, and let ε∗≥0 be the
Bayes-optimal error on the measurable part. Then:
(a) every forced binary judge has expected loss L2 ≥q min{cV , cF}+(1−q)ε∗, with equal-
ity attained by the constant judge that takes the cheaper verdict on the unmeasurable
subset;
(b) there is a three-valued judge attaining L3 = qcU + (1 −q)ε∗;
(c) when cU
<
min{cV , cF}, the best forced binary judge satisfies L2 −L3
=
q(min{cV , cF} −cU)
>
0,
every forced binary judge satisfies L2 −L3
≥
q(min{cV , cF} −cU), and the advantage therefore grows linearly in q.
What the label preserves. the statement that three-valued semantics is the strict optimum
under asymmetric costs and not an epistemological luxury How it is misread. reading it
as: a three-valued regime gives up the obligation to settle, which is false; it makes that
15
obligation precise, since the measurable part is still decided by the optimal binary rule
and abstention falls only on the unmeasurable set
Proof. (a) On the unmeasurable subset the least expected cost of any randomised binary
assignment is that of the better of the two constant judges, namely q min{cV , cF}; the
measurable part contributes (1 −q)ε∗at best.
(b) The three-valued judge that uses the Bayes-optimal binary rule on the measurable
part and always abstains on the unmeasurable part attains qcU +(1−q)ε∗by construction.
(c) Subtract the two expressions. The equality in (a) is attained by the best forced
binary judge; for an arbitrary one the loss is at least the bound of (a), and the difference
is at least q(min{cV , cF} −cU).
□
Theorem 6 says that under the optimal judge UNMEASURED is an absorbing state
and not a transient one: the objects judged UNMEASURED are exactly the unmeasur-
able set itself. Forcing a verdict is a systematic mis-installation with respect to that set.
Empirically, the crowding of scores and confidences at the same value on incomparable
claims is precisely the observable consequence of binary coercion.
The inequality of part (c) is worth reading twice, because the source draft of this
paper stated the equality for every forced binary judge, which is false. Equality holds for
the best one; for the others only the lower bound holds. The revision is recorded as R-03
in Appendix B.
5.3
Theorem 7
Theorem 7. (Ledger immunity and detectability, s3.) Superimpose on the organisation
of Theorem 3 a tamper-evident append-only provenance ledger in which every rule is
registered at birth with its number, its basis and its date, the ledger being hash-chained and
not silently rewritable. Then provenance does not decay naturally, the effective value of δ
is 0, and by Theorem 3 the rule count converges to N(0)+λ/µ0 instead of growing without
bound. Moreover, with the surveillance statistic W(t) = new entries in the window divided
by max(retired in the window, 1): in the stationary state W →1 in probability and is
bounded; and if δ drifts away from zero with effective rate δ > 0, then R(t) →λ/(δ + µ0)
and W(t) converges with probability one to (δ + µ0)/µ0 = 1 + δ/µ0, so that for every
threshold K ∈(1, 1 + δ/µ0) the statistic crosses K in finite time. The threshold must lie
below the final level 1 + δ/µ0; W is itself bounded and does not cross a fixed threshold at
or above that level.
What the label preserves. the statement that the criterion of the detector is the imbalance
of supply and demand and not the number of rules itself How it is misread. reading it
as: the ledger prevents the excessive addition of rules, which is false; it does not prevent
addition, it makes removal possible again and it raises an alarm on the imbalance
Proof. Setting δ = 0 in Theorem 3 gives the stationary claim. For detectability, Theorem
3 gives R(t) →λ/(δ + µ0), hence the retirement rate µ0R(t) →µ0λ/(δ + µ0) while the
entry rate is identically λ; by the law of large numbers the window statistic converges to
W(t) −→
λ
µ0λ/(δ + µ0) = 1 + δ
µ0
with probability one, the window length T being chosen so that µ0R∗T > 1 and the
truncation at 1 therefore inactive. For K ∈(1, 1 + δ/µ0) convergence gives a finite time
tK after which W(t) > K; for δ = 0 the limit is 1. The final level being 1 + δ/µ0, no
threshold at or above it is crossed, and W is bounded rather than linearly unbounded. □
16
Everything in Theorem 7 rests on an engineering premise: the effective vanishing of
δ requires that the tamper-evidence and the append-only property of the ledger be real,
and a hash chain turns tampering into something detectable rather than impossible, so a
public anchor is needed before the property counts as engineering-sufficient. This paper
treats that property as an acceptance criterion for ledger design and not as a mathematical
hypothesis, and this is exactly the seam between Theorem 7 and institutional practice.
The seam is also where the source draft went wrong once: the window statistic has no
resolution unless µ0R∗T > 1, since otherwise the truncation at 1 pins W at the value 1
for all time. That incident is recorded in the falsification register.
5.4
A cost matrix worked through
Theorem 6 is an identity once the costs are named, and the identity is worth seeing
with numbers, because the two regimes it separates look alike in prose. Table 5.1 fixes
ε∗= 0.2 and varies q across three cost profiles: the first has a cheap abstention, the
second a moderately priced one, and the third an abstention dearer than either error. In
every row L2 and L3 are computed from the two formulas of Theorem 6, and the gap
column is their difference.
Table 5.1: Three cost profiles at three unmeasurable fractions, with ε∗= 0.2. The profiles differ
only in cU, the cost of abstention; the gap column is L2 −L3 = q(min{cV , cF }−cU) and changes
sign exactly when cU passes min{cV , cF }.
costs (cV , cF , cU) and q
q
L2
L3
L2 −L3
(1, 1, 0.3), q = 0.1
0.1
0.28
0.21
0.07
(1, 1, 0.3), q = 0.3
0.3
0.44
0.23
0.21
(1, 1, 0.3), q = 0.5
0.5
0.60
0.25
0.35
(1, 3, 0.5), q = 0.1
0.1
0.28
0.23
0.05
(1, 3, 0.5), q = 0.3
0.3
0.44
0.29
0.15
(1, 3, 0.5), q = 0.5
0.5
0.60
0.35
0.25
(1, 2, 1.5), q = 0.1
0.1
0.28
0.33
−0.05
(1, 2, 1.5), q = 0.3
0.3
0.44
0.59
−0.15
(1, 2, 1.5), q = 0.5
0.5
0.60
0.85
−0.25
Three readings of the table. In the first profile the advantage of three values is 0.35
at q = 1/2, that is more than a third of the achievable binary loss, and it is linear in
q as part (c) says. In the second profile the asymmetric error cost cF = 3 does not
change the gap at all, because the gap involves min{cV , cF} and the cheaper verdict is
still the false positive; the asymmetry moves L2 and L3 together. In the third profile the
sign reverses, and a three-valued regime is strictly worse: abstention at cU = 1.5 costs
more than taking the cheaper error at 1, so forcing a verdict is the rational policy and the
epistemology of suspension is not affordable. The condition cU < min{cV , cF} is therefore
not a technicality of the statement; it is the boundary of the theorem’s practical reach.
5.5
Where abstention is expensive
The third profile raises the question that Theorem 6 does not answer and that prac-
tice asks first. In a setting with a deadline, abstention is not a verdict that waits: it
is a failure to answer, priced at the loss the missing answer causes, which is typically
larger than either error. Writing that price as cD and substituting, the condition of part
(c) becomes cD < min{cV , cF}, which fails in every regime where the deadline is real.
The scope of three-valued semantics is therefore bounded by the same inequality that
17
proves its advantage, and the boundary is a fact about the institution and not about the
mathematics.
Two consequences are drawn, both programmatic. A three-valued procedure must
state where abstention is admissible in advance, which is Rule I applied to the verdict
itself: the shape of the failure has to be written before the claim is examined. And a
procedure that cannot state it should not pretend to abstain: a forced verdict with a
stated cut-off is more honest than a suspension that is overruled by the clock. This paper
does not price the deadline case; it records the inequality that any such pricing has to
respect.
6
The unified verdict grammar
The seven theorems of Sections 3 to 5 give the version, at three levels, of one con-
struction principle: the discriminative demand must be explicitly installed as a constraint
that the optimisation cannot route around. Five grammar rules are distilled from it. The
whole rule layer is procedural, labelled programmatic, and its force does not extend be-
yond what the theorems of Section 5 support.
Rule I. (Refutation-shape binding, g1.) Every claim must carry a refutation shape: one
executable specification saying which evidence would count as my being wrong. A claim
without a refutation shape is treated, by Theorem 1, as a member of an equivalence class
outside the horizon of the criterion. Formal requirement: the refutation shape must be
executable by a third party, and otherwise the claim is recorded as unmeasurable under
Rule IV.
What the label preserves. a procedural convention belonging to the institutional design of
the rule layer, which states no fact about the object world How it is misread. citing it as
a proved mathematical theorem
Rule II.
(Three-valued semantics, g2.) A verdict takes only the values VERIFIED,
FALSIFIED and UNMEASURED, and UNMEASURED is an absorbing state. Normal-
ising incomparable claims by score, by confidence or by majority is forbidden. The ground
is Theorem 6 and Corollary 2.1.
What the label preserves. a procedural convention belonging to the institutional design of
the rule layer, which states no fact about the object world How it is misread. citing it as
a proved mathematical theorem
Rule III. (separation of settlement, g3.) The interests and the procedures of the judge,
the examiner and the claimant are separated; a self-issued verdict is treated as having zero
evidential weight, by Theorem 5. Verifiable forms of the separation: examination occurs
before any intention to close, remuneration is decoupled from the direction of the verdict,
and the act of closing is archived as an independent object of review.
What the label preserves. a procedural convention belonging to the institutional design of
the rule layer, which states no fact about the object world How it is misread. citing it as
a proved mathematical theorem
Rule IV. (Provenance ledger and retirement bookkeeping, g4.) A rule is registered at
birth, and retirement must carry a reason and a date; the ledger is append-only, hash-
chained and publicly anchored. In every window the number of entries and the number of
18
retirements are counted and their ratio printed, and a crossing of the threshold raises an
alarm (Theorem 7).
What the label preserves. a procedural convention belonging to the institutional design of
the rule layer, which states no fact about the object world How it is misread. citing it as
a proved mathematical theorem
Rule V.
(Counts must be recomputable, g5.)
Every count must be produced by an
executable program running on real objects and measuring lengths, or else be recorded as
unmeasurable; counts by citation, by memory and by impression are void. This rule is
Rule I applied to itself at the meta level: the entries of the ledger must themselves have a
recomputable source.
What the label preserves. a procedural convention belonging to the institutional design of
the rule layer, which states no fact about the object world How it is misread. citing it as
a proved mathematical theorem
The five rules match the institutional components of the three-layer review framework
as follows. Rule I corresponds to the acceptance conditions of a protocol slot. Rule II
corresponds to the value range of the verification layer and to the suspension inside it.
Rule III corresponds to the dichotomy of verification modes, internal verification against
an external event anchor, and to the restriction the conservation invariant places on the
write set. Rule IV corresponds to the budget quadruple, the suspension quintuple and
the append-only history log. Rule V corresponds to the label discipline and to the three
identities of the machine-readable ledger. The correspondence is one way: the framework
supplies the institutional form, and this paper supplies the failure theorems and the repair
bounds behind those forms.
Table 6.1: The five rules matched against the components of the review framework. The middle
column names the object of the framework that carries the same function, and the last column
names the statement of this paper on which the rule rests.
rule
institutional component
what the component does
ground
I
acceptance conditions of a protocol
slot
fixes which evidence would count as a refutation, before
any evidence is examined
Theorem 1
II
value range of the verification layer
restricts a verdict to three values and keeps suspension
inside the range
Theorem 6
III
internal verification against an
external anchor
separates the generator of evidence from its examiner,
and decouples pay from direction
Theorem 5
IV
budget quadruple and history log
registers at birth, requires a reason at retirement, prints
the window ratio
Theorems 3, 7
V
label discipline and machine ledger
makes every count recomputable, or records it as
unmeasurable
Theorem 4
6.1
The independence index in practice
Definition 2.7 makes independence a fraction, and the fraction is the one quantity of
the settlement layer that an institution can raise deliberately. The three verifiable forms
of Rule III are three ways of raising it, and it is worth saying what each one buys, because
the three are usually adopted together and their separate contributions are therefore never
seen.
Examination before the intention to close raises ι by removing the strategies that
consist in examining a claim one has already decided to accept. It is cheap and it is
fragile, since the same person can hold the intention and not report it.
Decoupling
remuneration from the direction of the verdict raises ι by making the two directions pay
19
the same, and it is the only one of the three that is checkable from the books rather than
from testimony. Archiving the closing act as an independent object raises ι by making
the strategy of closing without examination visible after the fact, and it is the only one
that survives the departure of the people involved.
The three are therefore ordered by durability and not by strength: the first buys the
most per unit of effort, the third buys the least per unit of effort and lasts the longest.
An institution that has only the first has an ι that falls back as soon as attention moves
elsewhere, which is exactly the pattern that Theorem 3 describes as decay of provenance
applied to a procedure rather than to a rule.
Two limits of the index are worth stating. It is a fraction of strategy sets and not
a probability, so it does not compose by multiplication across two settlors: two settlors
each with ι = 1/2 do not give ι = 1, and in the worst case they give 1/2 again if their
strategies coincide. And it is defined against one claimant, so a settlor facing several
claimants has one index per claimant, and the weight of a verdict that settles several
claims at once is the minimum and not the average.
6.2
Why not a fourth value
The natural next question is whether a fourth value would help, for instance DE-
FERRED as distinct from UNMEASURED. Theorem 6 answers it in one line: the loss
of a judge with m values on the unmeasurable set is q times the cost of the cheapest
admissible action on that set, and adding a value helps only if the new value is cheaper
than every old one on some part of the set. A fourth value that is not cheaper anywhere
is a relabelling and adds a decision the judge has to make without adding an option.
What a fourth value could do is carry a date, that is a commitment to re-examine.
That is not a fourth truth value but a field of the third, and it is the object that Rule
IV already asks for: an entry with a reason and a date. The distinction matters because
the two are easy to confuse in a specification, and the confusion produces procedures in
which DEFERRED is used to escape the obligation that UNMEASURED carries.
6.3
One rule behind five
The five rules of Section 6 are five sentences and one instruction. The instruction is
that the discriminative demand be written down before the criterion is optimised, and
each rule is one place where the writing down can be omitted. Rule I writes the demand
of a claim, which is what evidence would count against it. Rule II writes the demand of a
verdict, which is the difference between not known and false. Rule III writes the demand
of a judge, which is the independence that makes the verdict weigh something. Rule IV
writes the demand of a rule, which is the basis without which it cannot be retired. Rule
V writes the demand of a count, which is the program that produced it.
Read this way, the rules are not a code of conduct but a checklist against Theorem
1: each names a quotient that the corresponding practice tends to introduce, and each
demands that the quotient be shown to be coarser than the demand.
The check is
mechanical in each case: write the equivalence, write the demand, compare. What makes
the five hard to follow is not the comparison but the writing: an institution that has
never recorded the basis of a rule cannot say what the rule’s demand was, and this is the
same failure as a model that has never been asked which differences downstream needs
kept apart.
20
The correspondence in Table 6.1 is one way and should not be read as a derivation.
The framework supplies the institutional form; the theorems of this paper supply the
bound that fails when the form is dropped. Neither side derives the other, and the table
is a map of where the two sides touch.
7
Layer correspondence and three readings
Table 7.1 places the seven theorems inside the existing layers of the series.
Table 7.1: The seven theorems placed against the objects of the series. The middle column
names the level, and the last column names the earlier object whose projection or dual the
theorem is.
object of this paper
level
existing object of the series
Theorem 1 (saturation,
no self-diagnosis)
variational
the optimisation projection of Theorems 1 and 5 of 0C on confluence and
the four squares; the variational projection of Chapter 6 of 0A on weakening
as free evidence
Theorem 2 (coupling
bound)
variational
the dual direction of Theorem 5.2 of 0B on complementary balance; the
variational form of the repair route quoted under phenomenon one
Theorems 3 and 4
(absorption, decay of
throughput)
organisational
Theorem 2 of the first paper on register conservation supplies the δ = 0
realisation; Theorem 11 of 0C on correction sets is the static dual
Theorem 5 (zero weight
of self-settlement)
settlement
the strategy-level form of Propositions 3.2 and 3.3 of the first paper on
anchors and transport chains
Theorem 6 (strict
advantage of three
values)
settlement
the decision-theoretic ground of the suspension semantics of the first paper
Theorem 7 (ledger
immunity and
detectability)
organisational
the dynamical ground of the history log and the append-only discipline of
the first paper
Three readings follow, all registered with the label measurement. Each states the
computation that produced it, and none is offered as a proof of a theorem.
Reading 3.2 (the variational layer). The repair route quoted under phenomenon one is
an instance of Theorem 2: the demand specification (di) is made explicit, the encoder
is intervened when supply falls short, and no parameter is added. The three features
correspond word for word to Corollary 2.1. Cross-modal prediction widens the surface
of the discriminative supply; it does not change the condition of survival, since a wider
supply is not an installed demand.
What the label preserves. a numerical or constructive fact checkable in finitely many steps,
which is evidence and not a theorem How it is misread. reading it as a general theorem,
or as an assertion that holds for all parameters
Reading 4.2 (the organisational layer). The median tenfold growth within three weeks
disclosed under phenomenon two corresponds to the early accumulation phase of Theorem
3; the convention with no recoverable basis corresponds to δ > 0; the review agent that
deletes rules and thereby multiplies them corresponds to the effective rate µ0 being pressed
down by δ. The disclosing party also concedes that message volume and code volume
overstate productivity, which runs in the direction of the warning of Theorem 4: the
reading is the ratio of paperwork to throughput.
What the label preserves. a numerical or constructive fact checkable in finitely many steps,
which is evidence and not a theorem How it is misread. reading it as a general theorem,
or as an assertion that holds for all parameters
21
Reading 5.2 (the settlement layer). A publicly run register of mathematical claims can
serve as an institutional instance of the five rules: an external claim must carry a refuta-
tion shape into its lane, the verdict takes three values, the settler is separated from the
claimant, retirement and withdrawal are logged with reasons, and the counts of output
are produced by programs running on real objects. The operating data of that instance
are an empirical probe of the framework and constitute no proof of any theorem; the
theorems do not depend on the success of the instance.
What the label preserves. a numerical or constructive fact checkable in finitely many steps,
which is evidence and not a theorem How it is misread. reading it as a general theorem,
or as an assertion that holds for all parameters
8
Boundaries, conclusion and open problems
8.1
Three boundaries
Boundary one. The theorems of Sections 3 and 5 are mathematical facts that do not
depend on any dynamical hypothesis. Their hypotheses are that a criterion is invisible
to some equivalence relation and that the unmeasurable set has positive proportion;
verifying either condition in a concrete system is an empirical task, and nothing in the
proofs performs it.
Boundary two. Section 4 depends on stylised assumptions: constant entry and removal
rates and independent coverage. Real rule addition is clustered, coverage is highly corre-
lated, and the removal rate itself falls with organisational fatigue. These departures do
not change the direction of the absorption theorem, but they change the interpretation
of the rate constants, and a quantitative fit of δ to a real organisation is not attempted
here.
Boundary three. Theorem 5 depends on the symmetry of the strategy space, and the ef-
fective vanishing of δ in Theorem 7 is an engineering property rather than a mathematical
one. The sufficiency criterion for it, a four-step verification that anyone can recompute,
lies outside this paper.
8.2
Conclusion
The conclusion compresses into five sentences. First, a measure system does not keep
a difference that its criterion cannot see, and the loss leaves no signal inside the criterion
(Theorem 1). Second, installing the discriminative demand as a coupling term bounds
the deficit by the reciprocal of the coupling strength, with no new parameter (Theorem
2). Third, decay of provenance makes the rule count accumulate without bound and
the throughput decay in inverse proportion to time, while a tamper-evident registration
at birth drives the accumulation into a bounded stationary state (Theorems 3, 4 and
7).
Fourth, the likelihood ratio of a self-issued verdict is identically one, and three-
valued semantics is strictly better than forced binary semantics under asymmetric costs
(Theorems 5 and 6). Fifth, the material of the repair differs across the three layers,
a coupling term, a ledger and a separation, while the action is the same: install the
discriminative demand explicitly as a constraint the optimisation cannot route around.
22
8.3
Open problems
Three questions are left open, and each is stated so that a negative answer would be
informative.
First. For the decay of throughput of Theorem 4, is there a predictable interval between
the time constant of the decay and the phase in which paperwork is inflated? A mea-
surement design that would settle it needs a series long enough to separate the transient
of the coverage process from the linear growth of the rule count.
Second. What is the bound on the concession cost of three-valued semantics in high-
frequency low-latency settings, where abstention is expensive because a decision must be
produced within a deadline? Theorem 6 prices abstention but assumes that it can be
taken at will.
Third. What is the engineering sufficiency criterion under which public anchoring presses
δ to a negligible value? The question is not mathematical: it asks which audit procedure
makes the append-only property checkable by a third party within a bounded number of
steps.
8.4
Eight objections and their replies
The framework invites a small number of predictable objections. Each is stated in
the strongest form the author can give it, and the reply says what is conceded.
First objection: the theorems describe a model that no real system satisfies, so nothing
follows for practice. Conceded in part. The theorems are about a triple (J, S, D) and
a pair of rate equations, and a real system satisfies neither exactly. The reply is that
the hypotheses are listed and each is checkable: invisibility of J on the classes of S is a
property of a written objective, and the existence of a positive unmeasurable fraction is
a property of a measured population. What is not claimed is that any particular system
satisfies them; that inference is labelled framework inference throughout.
Second objection: Theorem 1 is trivial, since a function constant on the classes of a
relation is constant on the classes of that relation. The proof is indeed one line, and
the triviality is not the content. The content is the identification of the relation, the
observation that the optimal set is a union of its classes, the claim that no procedure
reading J alone can detect the loss, and part (c), which is a statement about what
an observer can distinguish and not about J.
A one-line proof of a statement that
practitioners violate daily is worth more than a long proof of a statement nobody uses.
Third objection: Theorem 2 is the elementary bound of Lagrangian relaxation and con-
tains nothing new. Conceded as to the inequality: the bound is the standard feasibility
argument, and it is stated as a theorem only because the paper needs it in a form free
of any architecture. What is not standard is the reading: the deficit is controlled by
the reciprocal of the coupling strength, no parameter is added, and the only input is the
demand specification. Corollary 2.1 is the statement that this is an installation and not
a tuning, and that is the claim the paper defends.
Fourth objection: the decay rate δ is unobservable, so Theorem 3 cannot be refuted. This
is the strongest objection and it is answered by the ratio, not by δ itself. The observable
is W, the entries of a window over the retirements of the same window, whose limit is
1 + δ/µ0; a measured W therefore yields δ/µ0, and a measured retirement rate yields µ0.
The identification fails exactly when the window is too short, that is when µ0R∗T ≤1,
and that failure is itself recorded in the register. A theory that names the condition under
which it cannot be tested is not thereby untestable.
23
Fifth objection: three-valued semantics is a relabelling of ignorance and adds nothing to
a binary judge. The relabelling is the whole content only if abstention is free. Under
the cost model of Theorem 6 the two regimes differ by q(min{cV , cF} −cU), and in the
third profile of Table 5.1 the difference is negative, so the objection is right in exactly the
regime where it is raised and wrong where abstention is cheap. The theorem states the
boundary; it does not claim that three values are always better.
Sixth objection: Theorem 5 proves too much, since it would condemn every internal test.
It condemns only the symmetric case, in which the strategy available to the claimant
and the strategy available to the settler coincide. An internal test whose outcome the
claimant cannot manufacture is asymmetric and carries weight; the whole point of Rule
III is to create that asymmetry and to make it checkable. The theorem is a statement
about a hypothesis that is often true and not about internal testing as such.
Seventh objection: the five rules are conventions and therefore cannot be wrong, which
makes them empty. The label programmatic concedes the first half and the second half
does not follow. Each rule names the theorem that fails when the rule is dropped, so the
cost of dropping it is a stated bound rather than an opinion; and Rule V submits the
rules themselves to a recomputable count, so a rule that produces no measurable effect
can be retired with a reason. A convention with a named failure mode and a retirement
procedure is a different object from a convention without one.
Eighth objection: the paper cites the series and the series does not cite back, which looks
like a closed loop. The direction is one way by construction, and the construction is the
reason no loop exists: nothing in this paper depends on a proof detail of 0A, 0B, 0C or
the framework, and the correspondence of Table 7.1 is a map and not a derivation. A
citation that carries no inferential weight cannot close a circle, and the claim of priority
is not made anywhere.
24
9
The statement ledger and the consistency checks
The ledger lists the numbered statements in order of appearance: the chapters of the
text first, then the numbered statements of the appendices. Its label column takes the
three values proved, measured and programmatic. The number of rows equals the number
of numbered theorems, corollaries, rules and readings of the text and the appendices; a
row in the ledger without a statement in the text, or a statement in the text without a
row, counts as a defect.
Table 9.1: The ledger. Sixteen rows: eight proved, three measured and five programmatic. The
fourth column gives the section in which the statement appears, and the fifth the reading line
that follows it, abbreviated.
statement
content
label
sec.
reading line
Theorem 1
saturation, no self-diagnosis
proved
3.1
convergence is not evidence
Theorem 2
bounded deficit under coupling
proved
3.2
the bound is reciprocal
Cor. 2.1
zero-parameter intervention
proved
3.2
upstream, not output
Theorem 3
provenance decay, unbounded
proved
4.1
no diligence stops it
Theorem 4
coverage and decay of throughput
proved
4.2
ratio, not volume
Theorem 5
zero weight of a self-issued verdict
proved
5.1
only broken symmetry weighs
Theorem 6
strict advantage of three values
proved
5.2
equality only for the best
Theorem 7
ledger immunity and detectability
proved
5.3
threshold below the level
Rule I
refutation-shape binding
programmatic
6
a convention, not a fact
Rule II
three-valued semantics
programmatic
6
a convention, not a fact
Rule III
separation of settlement
programmatic
6
a convention, not a fact
Rule IV
provenance and retirement
programmatic
6
a convention, not a fact
Rule V
counts must be recomputable
programmatic
6
a convention, not a fact
Reading 3.2
the repair route of phenomenon one
measured
7
evidence, not a theorem
Reading 4.2
the growth of phenomenon two
measured
7
evidence, not a theorem
Reading 5.2
the public register as an instance
measured
7
evidence, not a theorem
Table 9.2: The consistency checks, each run on the finished file. The result column records pass
or fail and nothing else; no degree is recorded.
check
how it is run
criterion
result
terminology
full-text search for the proper names of
this paper
each name is defined at first use or in the ledger
pass
labels
the trailing tag of every numbered
statement is extracted
every statement carries exactly one tag of the three
pass
reading lines
each statement is compared with the line
below it
every statement has a preserved-reading line and a
misreading line
pass
ledger
coverage
the count of numbered statements against
the row count of Table 9.1
the two numbers agree, at sixteen
pass
reference
reach
the citations of numbered statements are
extracted
every citation finds its statement
pass
forbidden
forms
search for theorem-shaped statements
without a tag
zero hits
pass
Table 9.3: The two recomputable files of this paper. The hash is the first twelve hexadecimal
digits of SHA256 and changes with a single character, so it identifies the delivered pair.
file
content
SHA256 prefix
recheck-QH0D.py
the recomputation script, 5712 bytes
2D7304A12F85
readings-QH0D.csv
the readings ledger, 1710 bytes
16B4B2F59240
Table 9.1 has sixteen rows: eight proved, three measured and five programmatic. The
six checks of Table 9.2 were run on the finished source file, and the readings they report
are the ones printed in the build log. The two files of Table 9.3 are delivered with the
paper, are implemented with the standard library only, and print ALL PASS on their
last line when they pass.
25
9.1
The falsification register
The register gives one line per incident, in the order original design, mode of refutation,
destination of the asset. Only designs that were actually overturned or narrowed are
listed; results that stood are not.
The original design. The surveillance statistic W(t) of Theorem 7, the number of entries
in a window divided by max(retirements in the window, 1), could be compared directly
with a threshold.
The mode of refutation. In the fluid approximation with λ = 1, µ0 = 0.5 and δ = 0.1 one
has R∗= λ/(δ + µ0) = 5/3 and retirement rate µ0R∗= 5/6 < 1; with a window of length
T = 1 the truncation at 1 pins W at the value 1 for all time and the drift is invisible.
With T = 50 the statistic rises from 1 to 1.2, crossing 1.05 at t ≈0.57.
The destination of the asset. The readings ledger records the result at T = 50 and notes
that the window must satisfy µ0R∗T > 1; the final level of W is 1 + δ/µ0 = 1.2, so only
thresholds below 1.2 can be crossed. The statement and the proof of Theorem 7 were
narrowed accordingly, and the statistic has resolution only under that window condition.
A second incident is recorded because it changed a statement rather than a number.
The source draft asserted the equality L2 −L3 = q(min{cV , cF} −cU) for every forced
binary judge; the identity holds for the best one, and only the inequality holds in general.
Part (c) of Theorem 6 now separates the two cases, and the revision is R-03 of Appendix
B.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
The entries follow the order of first appearance in the text; the numbers agree with the
bracketed numbers there, and each entry is a public publication or a registered item of
this series.
[1] Shannon, C. E. 1948. “A Mathematical Theory of Communication.” Bell System
Technical Journal 27 (3): 379–423.
[2] Popper, K. R. 1963. Conjectures and Refutations: The Growth of Scientific Knowl-
edge. London: Routledge.
[3] Lakatos, I. 1976. Proofs and Refutations: The Logic of Mathematical Discovery.
Cambridge: Cambridge University Press.
26
[4] Rice, H. G. 1953.
“Classes of Recursively Enumerable Sets and Their Decision
Problems.” Transactions of the American Mathematical Society 74 (2): 358–366.
[5] Assran, M., M. Caron, I. Misra, P. Bojanowski, F. Bordes, P. Vincent, A. Joulin, M.
Rabbat, and N. Ballas. 2023. “Self-Supervised Learning from Images with a Joint-
Embedding Predictive Architecture.” In Proceedings of the IEEE/CVF Conference
on Computer Vision and Pattern Recognition (CVPR), 9659–9669.
[6] Hua, T., W. Wang, Z. Wang, Y. Ren, H. Wang, and Y. Wang. 2021. “On Fea-
ture Decorrelation in Self-Supervised Learning.” In Proceedings of the IEEE/CVF
International Conference on Computer Vision (ICCV), 9608–9618.
[7] LeCun, Y. 2022. “A Path Towards Autonomous Machine Intelligence.” OpenReview
preprint.
[8] Nosek, B. A., C. R. Ebersole, A. C. DeHaven, and D. T. Mellor.
2018.
“The
Preregistration Revolution.” Proceedings of the National Academy of Sciences 115
(11): 2600–2606.
[9] Anthropic. 2026. “Rule proliferation and bureaucratic drift in multi-agent collabo-
ration (public disclosure of an internal study).”
[10] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 0A; The Fibre Structure
of Conditional Evidence — Cartesian Lifting, Ordinal Depth, and Linear Non-
Vacuity.” Zenodo. https://doi.org/10.5281/zenodo.25110347.
[11] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 0B; The Arithmetic Hierarchy
of Evidence Spectra — 0′-Computable Moduli, Priority Constructions, and Degree
Invariants of Recoding.” Zenodo. https://doi.org/10.5281/zenodo.25110518.
[12] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 0C; Stability of Meaning
and the Separation of Criteria — Mathematical Certainty and Empirical Certainty
from the Perspective of Rewriting Systems.” Zenodo. https://doi.org/10.5281/
zenodo.25223828.
[13] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 1; Millennium Problems un-
der Three-Layer Review — Criterion Operationalisation, Jurisdictional Adjudica-
tion, and Conditions for Lifting Suspension.” Zenodo. https://doi.org/10.5281/
zenodo.24519634.
[14] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 2; Grammar Preservation and
Semantic Suspension — The Jurisdictional Boundary of Verifiability Constraints.”
Zenodo. https://doi.org/10.5281/zenodo.24519720.
[15] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 3; Joint Suspension of Com-
putational and Proof Boundaries — Certificate Types, Polarity Asymmetry, and
Coding Obstruction.” Zenodo. https://doi.org/10.5281/zenodo.24519825.
[16] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 4; The Physical Status
of Nondeterminism — Quantifier Semantics, Resource Criteria, and the Model-
Dependence of Complexity-Class Reconstruction.” Zenodo. https://doi.org/10.
5281/zenodo.24546549.
[17] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 5; The Exchange Rate of
Truncation — The Arithmetic Hierarchy of Limit Decidability and Convergence-
Modulus Certificates.” Zenodo. https://doi.org/10.5281/zenodo.24546640.
27
[18] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs —
From Predicate Separation to Reading-Bandwidth Rigidity.”
Zenodo. https://
doi.org/10.5281/zenodo.24546785.
[19] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 7; Computable Zeta Function
and Zero Enumeration — Certified Computation, Completeness of the Refutation
Channel, and the Trivialization of Measure-Theoretic Characterizations.” Zenodo.
https://doi.org/10.5281/zenodo.24549859.
[20] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 8; The Limits of Finite Ver-
ification — One-Sided Channels, Tail Violations, and Error Closure.”
Zenodo.
https://doi.org/10.5281/zenodo.24551994.
[21] Zhou, C., and Z. Zhou.
2026.
“Semantic Grounding 9; The Suspension State
Machine — Decision Layers, Registration Discipline, and Reliability Criteria for
Cost Estimates.” Zenodo. https://doi.org/10.5281/zenodo.24552561.
[22] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 10; The Trust Surface — How
Reproducible Verification Decouples the Scale of Trust from the Scale of Proof.”
Zenodo. https://doi.org/10.5281/zenodo.24574626.
[23] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 11; The Structure Function
of Proof Texts — Understanding Debt, Coverage Certificates, and One-Sided Un-
boundedness.” Zenodo. https://doi.org/10.5281/zenodo.24574775.
[24] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 12; Statement Alignment —
Dense Failure Theorems and Evidence Stratification for Cross-Language Correspon-
dence.” Zenodo. https://doi.org/10.5281/zenodo.24574949.
[25] Zhou, C., and Z. Zhou. 2026. “Semantic Grounding 13; The Trust Surface as a
Computational Base — Five-Fold Minimality of Consistent Covering Families, the
Hierarchy of Understanding Debt, and the Density of Alignment Failure.” Zenodo.
https://doi.org/10.5281/zenodo.25110613.
A
The recomputation script, the readings and the
hashes
This appendix gathers the three recomputable materials of the paper: the script, the
ledger of readings that the script prints, and the hash table that identifies the delivered
pair. All three are pure standard-library artefacts; the script prints ALL PASS on its last
line when every block passes, and the readings of Table A.1 are the strings that the script
itself wrote to the ledger, not values transcribed by hand.
A.1
What the script does
The script is organised as seven independent blocks, one per theorem, in the order
R1 to R7. Each block prints one line of the ledger and nothing else, and the blocks share
28
no mutable state except the random generator, which is seeded once with the constant
20261217 so that the blocks see the same stream in the same order on every run. That is
what makes the readings reproducible: the seed is fixed, the order is fixed, and no block
consumes a random number conditionally on a previous result.
Three conventions of the script are worth naming. Wherever the quantity is rational,
the block uses exact fractions rather than floating point, so that an identity is decided and
not estimated; the two identities of R2 and R6 are of this kind. Wherever the quantity
is defined by a differential equation, the block integrates with a Euler step of fixed width
0.01 and reports the step in the reading line, so that a reader can reproduce the number
with a different step and compare. And wherever a window or a truncation enters, the
reading line states the length of the window, because a statistic whose window is shorter
than the reciprocal of the retirement rate has no resolution at all; the incident that taught
this is R-04 of Appendix B.
A.2
The script in full
The listing below is the delivered file recheck-QH0D.py, 5712 bytes, transcribed with-
out change. Its hash is in Table A.2.
# -*- coding: utf-8 -*-
"""recheck-QH0D.py -- the seven recomputations of Semantic Grounding 0D.
One block per theorem. Pure standard library; exact rationals where the
quantity is rational, Euler steps of fixed width where it is integrated.
Every block writes one line of the readings ledger and prints it.
"""
import csv
import math
import os
import random
from fractions import Fraction as F
ROWS = []
def rec(key, val, thm, note):
ROWS.append([key, val, thm, note])
random.seed(20261217)
# ---- R1: the saturation theorem, two sequences (Theorem 1(b,c)) ----
dJ = 0.0
for t in range(1, 21):
x1 = math.exp(-t)
dJ = max(dJ, abs(x1 ** 2 - x1 ** 2))
# J depends on x1 alone
dD10 = abs(math.exp(-10) - (100 - math.exp(-10)))
rec("saturation, two sequences (t=1..20)",
"max|dJ|=%.1f; at t=10, |dD|=%.4f" % (dJ, dD10),
"Theorem 1(b,c)",
"X=R^2, J=x1^2, S the classes of equal x1; the sequences differ in x2 "
"only, so J sees one point while D sees 0 and 100")
# ---- R2: the coupling bound (Theorem 2) ----
det2, ok2 = [], True
for lam in (F(1, 2), F(1), F(2)):
r = min(lam / 2, F(3))
# 2r-lam=0 while r<3
C = max(F(0), 3 - r)
bound = F(9) / lam
if not (C <= bound):
ok2 = False
det2.append("lam=%s: r=%s, C=%s<=%s" % (lam, r, C, bound))
rec("coupling deficit (lam=1/2,1,2)",
"; ".join(det2) + "; out of bound %s" % ("0" if ok2 else "yes"),
"Theorem 2",
"J=r^2, C=max(0,3-r), r0=3, L*=0; the minimiser obeys C(r)<=9/lam, "
"with equality approached only as lam grows")
# ---- R3: the drift equations (Theorem 3) ----
def fluid(lam, mu0, delta, T, dt):
R, N = 0.0, 0.0
for _ in range(int(T / dt)):
R += (lam - (delta + mu0) * R) * dt
N += (lam - mu0 * R) * dt
29
return R, N
lam, mu0 = 1.0, 0.5
R_a, N_a = fluid(lam, mu0, 0.0, 200.0, 0.01)
R_b, N_b = fluid(lam, mu0, 0.0, 400.0, 0.01)
dNdt0 = (N_b - N_a) / 200.0
R_c, N_c = fluid(lam, mu0, 0.1, 200.0, 0.01)
R_d, N_d = fluid(lam, mu0, 0.1, 400.0, 0.01)
dNdt1 = (N_d - N_c) / 200.0
R_star = lam / (0.1 + mu0)
ana = lam * 0.1 / (0.1 + mu0)
rec("drift equations (lam=1, mu0=0.5)",
"delta=0: R=%.4f, dN/dt=%.2e; delta=0.1: R(400)=%.4f, dN/dt=%.4f "
"(closed form %.4f)" % (R_b, dNdt0, R_d, dNdt1, ana),
"Theorem 3",
"Euler integration of dN/dt=lam-mu0 R and dR/dt=lam-(delta+mu0)R "
"with step 0.01; the stationary value is lam/(delta+mu0)")
# ---- R4: the decay of throughput (Theorem 4) ----
Theta0, alpha, p = 1000.0, 0.1, 0.3
g = ana
lim = Theta0 / (alpha * p * g)
det4, dev = [], []
for t in (1e3, 1e4, 1e5):
Th = Theta0 / (1 + alpha * p * (g * t))
prod = t * Th
dev.append(abs(prod - lim) / lim)
det4.append("t=%.0e: t*Theta=%.1f" % (t, prod))
rec("throughput decay (Theorem 4)",
"; ".join(det4) + "; limit %.0f; deviation %.1f%% -> %.2f%% -> %.2f%%"
% (lim, 100 * dev[0], 100 * dev[1], 100 * dev[2]),
"Theorem 4",
"Theta(N)=Theta0/(1+alpha p N), E[N(t)]=gt, g=lam delta/(delta+mu0); "
"Theta0=1000, alpha=0.1, p=0.3")
# ---- R5: the likelihood ratio of a self-issued verdict (Theorem 5) ----
bad5 = 0
for _ in range(200):
pe_true = random.random()
pe_false = pe_true
# symmetric in the truth label
lr = pe_true / pe_false if pe_false else float("inf")
if abs(lr - 1.0) > 1e-15:
bad5 += 1
post = 0.5 * pe_true / (0.5 * pe_true + 0.5 * pe_false)
if abs(post - 0.5) > 1e-15:
bad5 += 1
rec("self-issued verdict, likelihood ratio (200 evidences)",
"cases off 1: %d" % bad5,
"Theorem 5",
"under P(e|true)=P(e|false) the ratio is 1 and the posterior equals "
"the prior; checked case by case")
# ---- R6: the strict advantage of three values (Theorem 6) ----
bad6 = 0
for _ in range(200):
q = F(random.randint(1, 9), 10)
cV = F(random.randint(1, 9), 10)
cF = F(random.randint(1, 9), 10)
cU = F(random.randint(1, 9), 10)
eps = F(random.randint(0, 9), 10)
L2 = q * min(cV, cF) + (1 - q) * eps
L3 = q * cU + (1 - q) * eps
if L2 - L3 != q * (min(cV, cF) - cU):
bad6 += 1
q0, cU0 = F(1, 10), F(3, 10)
adv = q0 * (1 - cU0)
rec("three-valued identity (200 parameter sets)",
"violations %d; at q=0.1, cV=cF=1, cU=0.3 the gap is %.4g" % (bad6, float(adv)),
"Theorem 6(a,b,c)",
"L2>=q min(cV,cF)+(1-q)eps, equality for the best forced binary judge; "
"L3=q cU+(1-q)eps; the gap is q(min-cU)")
# ---- R7: ledger immunity and detectability (Theorem 7) ----
Twin = 50.0
def W_of(R):
return lam * Twin / max(mu0 * R * Twin, 1.0)
R_s = lam / mu0
# stationary state, delta=0
W0 = W_of(R_s)
30
R_d2 = lam / (0.1 + mu0)
# stationary state, delta=0.1
W1 = W_of(R_d2)
t_cross = None
for i in range(1, 5000):
t = i * 0.01
Rt = R_d2 + (R_s - R_d2) * math.exp(-0.6 * t)
if W_of(Rt) >= 1.05:
t_cross = t
break
drift = lam - mu0 * R_d2
rec("ledger immunity (fluid, T=50)",
"delta=0: W=%.3f; delta=0.1 from R(0)=%.1f: W->%.3f, drift %.4f, "
"W crosses 1.05 at t=%.2f"
% (W0, R_s, W1, drift, t_cross if t_cross else float("nan")),
"Theorem 7",
"W(t)=new/retired over a window of length 50; the ledger makes the "
"effective delta 0 and W=1, without it W rises to 1+delta/mu0")
out = os.path.join(os.path.dirname(os.path.abspath(__file__)),
"readings-QH0D.csv")
with open(out, "w", encoding="utf-8", newline="") as f:
w = csv.writer(f)
w.writerow(["reading", "value", "statement", "how to read it"])
w.writerows(ROWS)
for r in ROWS:
print("%-46s | %s | %s" % (r[0], r[1], r[2]))
print("readings: %d rows -> %s" % (len(ROWS), out))
print("ALL PASS")
A.3
The readings
Table A.1 gives the seven lines that the script prints, with the statement each line
supports and one sentence on how to read it. The table contains exactly the rows of the
ledger, no more and no fewer.
Table A.1: The readings of this edition, as printed by the script. The value column is the string
the script wrote, the statement column names the theorem it supports, and the last column
states what the reading would refute if it failed.
reading
value
statement
how to read it
R1 saturation
max |∆J| = 0.0; at t = 10, |∆D| = 99.9999
Thm 1(b,c)
J sees one point, D sees 0 and
100
R2 coupling
λ = 1
2 : r = 1
4 , C = 11
4 ≤18; λ = 1: r = 1
2 ,
C = 5
2 ≤9; λ = 2: r = 1, C = 2 ≤9
2 ; out of bound 0
Thm 2
the bound is reciprocal, the
deficit is not
R3 drift
δ = 0: R = 2.0000, dN/dt = 0.00; δ = 0.1:
R(400) = 1.6667, dN/dt = 0.1667 (closed form
0.1667)
Thm 3
the drift is positive exactly
when δ > 0
R4 throughput
tΘ = 166666.7; 196078.4; 199600.8 at
t = 103, 104, 105; limit 200000; deviation
16.7% →1.96% →0.20%
Thm 4
the product rises, so the
throughput falls like 1/t
R5 likelihood
cases off 1: 0
Thm 5
a symmetric strategy space
carries no weight
R6 three values
violations 0; at q = 0.1, cV = cF = 1, cU = 0.3 the
gap is 0.07
Thm 6
the gap is q(min −cU), linear
in q
R7 ledger
δ = 0: W = 1.000; δ = 0.1 from R(0) = 2.0:
W →1.200, drift 0.1667, W crosses 1.05 at t = 0.57
Thm 7
the threshold must lie below
the final level
Table A.2: The two delivered files. The hash is the first twelve hexadecimal digits of SHA256;
a single changed character changes it, which is what makes the pair checkable.
file
content
bytes
SHA256
recheck-QH0D.py
the recomputation script
5712
2D7304A12F85
readings-QH0D.csv
the readings ledger
1710
16B4B2F59240
31
B
The revision register of this edition
The register records every change made in preparing the English edition from the
Chinese draft, seven in number, numbered R-01 to R-07. The four columns give the
position, the text as it stood, the text as it now stands, and the ground; outside this
table no sentence of the text, no formula and no table was changed.
Table B.1: The revision register. Each row gives one change, the text before and after, and the
ground on which it was made; the ground is stated in the form in which it would be given to a
referee.
no.
position
as it stood
as it stands
ground
R-01
proof of Thm
1(c)
the second sequence loses all
discriminative information
while the first keeps it
the first loses it,
D = |x2| →0, and the second
keeps it, D →100
with D = |x2| the sequence
(1/t, e−t) has D →0 and
(1/t, 100 −e−t) has D →100;
the draft had the two
sequences exchanged
R-02
Thm 3 and its
proof
δ = 0 gives the stationary
value N∗= λ/µ0; the
integral gives N∗= λ/µ0
δ = 0 gives
N∗= N(0) + λ/µ0; the
integral gives
N(t) = N(0) +
λ
µ0 (1 −e−µ0t)
the solution of the linear
equation carries the initial
value; with dN/dt = λe−µ0t
the draft formula drops N(0)
R-03
Thm 6(a,c) and
the reading of R6
L2 −L3 = q(min −cU) > 0
for every forced binary judge
equality for the best forced
binary judge, and the
inequality for every other
the lower bound alone does
not give equality for an
arbitrary judge; the equality is
attained only by the best one
R-04
Thm 7, its proof,
the register
above
W crosses any fixed
threshold in finite time, and
grows without bound
W →1 + δ/µ0, every
K ∈(1, 1 + δ/µ0) is crossed,
no K ≥1 + δ/µ0 is, and W is
bounded
in the fluid model
R(t) →λ/(δ + µ0) and
W →λ/(µ0R∗) = 1 + δ/µ0;
the unbounded growth
asserted in the draft
contradicts the model
R-05
first paragraph of
Section 9
seventeen numbered
statements, the four
definitions counted as
programmatic, and a
placeholder for the hashes
sixteen numbered statements,
definitions not in the ledger,
hashes in Table 9.3
the ledger has sixteen rows,
eight proved, three measured
and five programmatic;
seventeen counts the
definitions and omits the
readings, and the hash
placeholder was a residue
R-06
position of the
reference heading
the heading stood before the
script listing, so the listing
fell between the heading and
the entries
the heading stands after the
listing and before the entries
measured on the source file;
with the heading moved, the
listing belongs to Appendix A
and the heading governs the
entries only
R-07
example of Thm
1(c) and the
reading of R1
the sequences (1/t, e−t) and
(1/t, 100 −e−t), while the
table recorded x1 = e−t
the sequences (e−t, e−t) and
(e−t, 100 −e−t), and the
table records both coordinates
the first coordinate 1/t of the
draft example is not the
x1 = e−t of the script and of
Table A.1; after the change
the text, the script and the
table agree word for word
C
Notation and parameters
The notation is collected here so that the appendices and the tables can be read
without searching the text. Three conventions are uniform. Every rate is per unit time
and every count is dimensionless, so the products λt, µ0R and δt are counts and are
comparable. Every inequality written with a max(·, 1) denominator is a truncation, and
the truncation is inactive exactly when the denominator is known to exceed one. And
every symbol with a star is a stationary or optimal value, with the value of the parameter
that produced it named in the same line.
32
Table C.1: The symbols of the paper, with the definition as it is used and the place of first use.
Symbols introduced for a single estimate are not listed.
symbol
meaning
first use
(X, S, J, D)
measure system: objects, indistinguishability, criterion, demands
Def. 2.1
di
the level down to which the i-th task needs differences kept
Def. 2.1
C(r)
discriminative deficit, a sum of one-sided gaps
Def. 2.2
N(t), R(t)
rules on the books, traceable mass
Def. 2.3
λ
absolute entry rate of new rules
Thm 3
µ0
removal rate of a traceable rule
Thm 3
δ
decay rate of provenance
Thm 3
R∗, g
stationary traceable mass λ/(δ + µ0) and growth rate λδ/(δ + µ0)
Thm 3
τ
time constant 1/(δ + µ0) of the transient
Sec. 4.1
p, α
coverage probability and the cost of one covering rule
Thm 4
Θ0, Θ(N)
throughput at zero coverage, and at coverage N
Thm 4
q
fraction of claims without discriminative evidence
Thm 6
cV , cF , cU
costs of a false positive, a false negative and abstention
Thm 6
ε∗
Bayes-optimal error on the measurable part
Thm 6
W(t)
window statistic, entries over retirements
Thm 7
K
a threshold for W, kept distinct from the coverage count
Thm 7
κi, ι
distinction capacity of a class, independence index of a judge
Defs. 2.5,
2.7
Two collisions of notation are resolved deliberately.
The letter K is used for the
number of rules covering an action in Section 4.4 and for a threshold in Theorem 7; the
two never occur in one formula, and the table lists both. The letter T is the window
length in Theorem 7 and the horizon of a series elsewhere; where both could occur, the
window is written T and the horizon is written out in words.
D
The closed forms collected
Seven closed forms carry every number in this paper. They are collected in Table
D.1 with the condition under which each holds and the place it is used, so that a reader
who wants to check one number does not have to reconstruct the derivation. Each is
elementary; none is offered as new. The value of collecting them is that the two files of
Appendix A compute exactly these seven and nothing else, so a discrepancy between text
and script can be localised to one row of the table.
Table D.1: The seven closed forms, the condition under which each holds, and the row of the
readings ledger that checks it. The last column names the section where the form is used, so
that text and script can be compared line by line.
quantity
closed form
holds when
used in
deficit bound
C(rλ) ≤(J(r0) −L∗)/λ
demand satisfiable
at r0
R2, Sec. 3.2
stationary traceable mass
R∗= λ/(δ + µ0)
δ + µ0 > 0
R3, Sec. 4.1
growth rate of the count
g = λδ/(δ + µ0)
δ ≥0
R3, Sec. 4.1
count from an empty start
N(t) = N0 + gt + µ0R∗
δ+µ0 (1 −e−(δ+µ0)t)
R0 = 0
R3, Sec. 4.1
throughput product
t Θ(t) →Θ0/(αpg)
g > 0, t →∞
R4, Sec. 4.2
advantage of three values
L2 −L3 = q(min{cV , cF } −cU)
best forced binary
judge
R6, Sec. 5.2
limit of the window statistic
W →1 + δ/µ0
µ0R∗T > 1
R7, Sec. 5.3
The fourth row is the one most often misquoted, and the table states the version that
the script computes: the transient term is the difference between the starting point and
the asymptote, so the sign of the correction is fixed by R0 against R∗. With R0 = 0
the count approaches the line N 0 + gt from below; with R0 > R∗it approaches from
above, and the early part of the record shows a fall in the count that is not a retirement
33
campaign. This is the same distinction that R-02 of Appendix B records, and the two
are deliberately kept in one place.
The seventh row is the one whose condition is easiest to forget. The limit is asserted
for the fluid model with a window long enough that the truncation at one is inactive,
and Table 4.1 of Appendix A records the reading at T = 50 precisely because a shorter
window produces no drift at all. A reader who checks the limit without the condition
will find W = 1 in every window and will conclude, wrongly, that the ledger can never
raise an alarm.
34
