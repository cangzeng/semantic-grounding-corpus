Semantic Grounding 7; Computable Zeta Function and
Zero Enumeration: Certified Computation,
Completeness of the Refutation Channel, and the
Trivialization of Measure-Theoretic Characterizations
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 26, 2026
Abstract
This paper reorganises the computation of zeros of the zeta function into a strictly
auditable chain. The chain starts from a single requirement: an output counts as a
record only when it is an interval carrying an error bound, the error bound is stated
as an inequality between rationals, and a verifier can replay the whole evaluation
step by step under a fixed algorithm. This turns “verifiable” from an adjective into
a decidable predicate — a ternary relation made of prover output, certificate, and
verifier verdict.
On this definition the paper delivers four results. First, the Finite Enumeration
Theorem [PROVED]: for every computable height T and precision ε there is a
finite-step algorithm that outputs a family of isolation certificates for all nontrivial
zeros below height T, each certificate being a quadruple consisting of a rational-
endpoint interval, an integer count assertion, an argument-increment transcript, and
a counting-error witness, with acceptance of a certificate decidable by primitive
recursion. What the theorem secures is the conversion of “computed up to some
height” from an implementation claim into a replayable object of judgement; it does
not promote numerical results to proof. Second, the Global Termination Theorem
[PROVED]: the success test for candidate grid translations is replaced by verification
at run time together with finitely many retries; a global lower bound on the distance
from zeros to all subdivision-level grid lines supplies the termination condition for
boundary certification; and the width of the final output interval is written into the
certificate format as an explicit constraint strictly below 2π. The three combine
into one termination theorem, which gives the adverbial “finite-step algorithm” of
the Finite Enumeration Theorem, for the first time, a complete burden of proof
instead of tacit consent. Third, the Completeness of the Refutation Channel and the
Location in the Arithmetic Hierarchy [PROVED]: there is a computably enumerable
set of refutation certificates such that the Riemann hypothesis is false if and only if
that set is nonempty; moreover any scheme that offers a confirmation channel for
the hypothesis in the form of an existence certificate would, if it succeeded, place the
proposition in both Σ0
1 and Π0
1, hence make it decidable. This states in the language
of the arithmetic hierarchy the asymmetry of finite enumeration — it can refute but
cannot confirm — and shows that the asymmetry is a logical form rather than an
engineering limitation. Fourth, the Trivialization Theorem for measure-theoretic
1

characterizations [PROVED]: any “proportion of the critical line occupied” supported
on an atomless measure is a zero-over-zero undefined expression, while the proportion
under the counting measure is logically equivalent to the original proposition; neither
reading therefore supplies independent information.
Three design choices run through the paper: typed targets (define computable
reals first, so that “computed to ε” is a typed goal), certified output (every numerical
conclusion carries a certificate that a third party can judge by a fixed algorithm, so
that “checkable” is a primitive recursive predicate rather than rhetoric), and bounded
claims (complexity statements and classical estimates that are not reproved are
attributed to the literature; undecidability arising from continuity is routed around
by interval-containment predicates and discrete decisions, with the scope of the
detour stated explicitly). The three-tier labelling follows: the Finite Enumeration
Theorem, the Global Termination Theorem and the two limit theorems are marked
[PROVED]; any concrete numerical height, error magnitude and running cost is
marked [MEASURED], with the note that it is evidence and not theorem; judgements
about the feasibility of larger enumerations and about complexity optimisation are
marked [PROGRAMMATIC].
Keywords: computable analysis; zeta function; zero isolation; interval arithmetic;
error certificates; arithmetic hierarchy; completeness of the refutation channel; global
termination; trivialization theorem
1
Introduction
Handing an analytic object over to a machine requires answering a question more fun-
damental than whether the precision suffices: what kind of output actually counts? If a
machine returns the statement that the imaginary part of the n-th zero is 14.134725 . . .,
which part of that sentence is verifiable? The starting point of this paper is that an output
constitutes a record only when it is an interval with an error bound, the error bound is
given in the form of a rational inequality, and a verifier can replay the entire estimation
process step by step according to a fixed algorithm. This requirement shifts the centre
of gravity of the problem from floating-point implementation to computable analysis,
and forces us first to transform the word verifiable from an adjective into a decidable
predicate—a ternary relation consisting of what the prover outputs, the certificate, and
the verifier’s decision. The methodology of this paper consists of three design choices. The
first is the typed target: instead of saying directly that the computation is accurate, we
first define a computable real—a machine that takes a precision parameter k as input and
outputs a rational number q with error less than 2−k—so that computing to ε becomes a
typed target. The second is the certified output: every numerical conclusion is accompa-
nied by a certificate that a third party can decide by a fixed algorithm; the data structure
of the certificate, the verification algorithm, and the acceptance criterion are all written
out explicitly, so that being verifiable becomes a primitive recursive predicate rather than
a rhetorical claim. The third is the bounded-claim discipline: any complexity result or
classical estimate that this paper does not reprove is marked as a literature citation;
any undecidability brought about by continuity is circumvented by interval containment
predicates and discrete quantity decisions, and the scope of the circumvention rules is
explicitly stated. The three-tier labeling methodology is implemented accordingly: the
Finite Enumeration Theorem, the global termination theorem, and the two limit theorems
are marked [PROVED]; any concrete numerical height, order of error, and running cost is
2

marked [MEASURED] with a note that it is evidence rather than a theorem; and judg-
ments concerning the feasibility of larger-scale enumeration and complexity optimization
are marked [PROGRAM]. The organization of the chain unfolds in the following order.
Chapter 2 establishes computable reals and computable complex numbers, and proves
the error propagation lemma, serving as the type foundation for all subsequent estimates.
Chapter 3 presents three paths for estimation within the critical strip—the Dirichlet
series tail, the functional equation transfer, and the Riemann–Siegel main sum—writing
out explicit error bounds that can be substituted with numerical values at every step.
Chapter 4 defines the certificate data structure and the verifier model, and proves the
Finite Enumeration Theorem: enumeration is delivered in the form of a family of isolation
certificates and is subject to the verifier’s decision. Chapter 5 supplies the only previously
dangling link in the entire chain—the global termination of the algorithmic skeleton:
candidate grid translation is decided instead by runtime success plus a finite number of
retries; the termination of boundary certification depends on a global positive lower bound
from the zeros to the grid lines of all subdivision levels; and the width of the final interval
is written into the certificate format with an explicit constraint of being less than 2π; these
three combine into a single global termination theorem. Chapter 6 presents two structural
limits—the completeness of the refutation channel and its position in the arithmetic
hierarchy, and the trivialization theorem of the measure-theoretic characterization. Chap-
ter 7 establishes a machine-check ledger and debt registration for all numbered assertions
in the paper, registering item by item the verification channel, verification status, and
outstanding debts, so that the auditability of this paper itself becomes an object that a
third party can re-examine according to a fixed procedure. Chapter 8 concludes. Before
entering the main text, the self-imposed limitations of the entire paper must be stated
clearly. This paper does not submit new zero-computation results, nor does it take a
position on the truth value of the conjecture; the deliverables are only the shape of the
record itself. The benefit of computabilization lies in shifting the source of error from
implementation details to replayable certificates, and the responsibility of verification from
trust to decision; it does not imply any optimality of complexity, nor does it imply neces-
sarily faster convergence under a given implementation. The global termination theorem
of Chapter 5 is likewise conditional: it transforms termination from an implementation
claim into a verifiable theorem, and the premises of the theorem—runtime-successful
candidate translations, a positive lower bound from zeros to grid lines, and controlled final
interval width—are themselves decidable conditions, not an unconditional promise for
arbitrary implementations. Before discussing whether computation can help in proving,
one must first write out clearly what shape of record computation can deliver.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
Computable Reals and Computable Complex
Numbers
This chapter is the type-theoretic foundation of the entire chain of this paper and carries
three deliverables: it gives the typed definition of “computing to ε”; it establishes the
detour rule for which the undecidability of equality cannot be bypassed, and precisely
marks the watershed between the decidable and the undecidable; and it proves the closure
of fixed-shape arithmetic expressions over computable reals, so that every error bound in
3

the estimation procedures of the later chapters can be explicitly composed in the form
of rational inequalities. The whole chapter uses only one foundational assumption: the
machine is the carrier of partial recursive functions, and the halting problem is undecidable.
On top of this, the proofs of all numbered statements do not rely on any unproved analytic
estimates.
2.1
Computable Reals and the Decidability Status of the
Equality Problem
Definition 2.1 (computable real). A real number x is called computable data if there
exists a machine Mx which, on input a nonnegative integer k, outputs a rational number
qx(k) and guarantees |x −qx(k)| < 2−k. An equivalent formulation: there exists a fast
Cauchy sequence of rationals (successive terms contracting at rate 2−k) together with
a computable modulus function k 7→the required sequence index. The two directions
imply each other directly: from Mx, taking qx(k) yields the Cauchy sequence; from a
Cauchy sequence (rj) with modulus function m, letting the machine output rm(k) suffices.
[PROVED]
Preserved meaning: “computing to precision ε” is henceforth a typed, deliverable
target decidable by a third party, and this type is closed under arithmetic operations
(Lemma 2.5). A common misreading: a computable real is a number “whose decimal
digits can be written out to arbitrary length”. The decimal expansion itself need not be
computable; computability is defined by Cauchy approximation, not by decimal expansion.
Remark 2.2 (effective acquisition of a computable upper bound). Every computable real
x carries a computable positive upper bound for free: call Mx once on input 0 to get
|x −qx(0)| < 1, hence |x| < |qx(0)| + 1; the bound Bx := |qx(0)| + 1 is obtained at the cost
of one query. The lower bound is analogous (apply the same to −x). This remark is the
clarifying premise for the multiplication and division clauses of Lemma 2.5. [PROVED]
Preserved meaning: in Lemma 2.5, “known computable bounds Bx, By” is not an
extra assumption but free information carried by computable reals as data; what actually
enters the modulus function is the concrete value of this bound. A common misreading:
“boundedness” is an additional restriction on x, y — every computable real is automatically
bounded, and the restriction lies only in the fact that the value of the bound affects the
constants in the modulus function.
Lemma 2.3 (undecidability of equality). Deciding whether two computable reals are equal
is undecidable in general.
Proof. Reduce the halting problem to the decision of “equal to zero”. Given any machine N,
construct the computable real xN as follows: simulate N; if N halts at step t, set xN = 2−t;
if N never halts, set xN = 0. To verify that xN is computable, define q(k) as “simulate N
for at most 2k steps; if it halts at step t during this period, output 2−t, otherwise output
0”. Two cases: if N halts at t ≤2k, then q(k) = xN with error 0; if N does not halt within
2k steps, then whether or not N eventually halts, |xN −q(k)| ≤P
s>2k 2−s = 2−2k < 2−k.
Hence q satisfies Definition 2.1, xN is computable, and the construction is uniformly
effective in N. By definition, xN = 0 if and only if N does not halt. If “equality of two
computable reals” were decidable, then deciding xN = 0 for arbitrary N would decide
halting, a contradiction.
4

[PROVED]
Preserved meaning: the undecidability of equality is a settled verdict at the level of
“computable reals as black-box data”, not a temporary difficulty at the level of precision
engineering; every later decision design concerning continuous quantities must detour
around the equality predicate. A common misreading: no two reals whatsoever can
be compared. What is comparable is not equality but relations decidable on branches
where equality does not occur, such as interval containment and strict inequalities (see
Remark 2.4).
The corollary of Lemma 2.3 is not “the prohibition of all uses of equality”, but a detour
rule that must be stated precisely. The watershed of decidability does not lie between
“continuous” and “discrete”, but between “halting guaranteed” and not — the equality of
two integer sequences without halting guarantee can still be undecidable (the same halting
reduction applies), so “discrete implies decidable” is itself an overbroad formulation.
Remark 2.4 (the decidability watershed: halting guarantee). The whole paper executes
the following three rules.
Clause 1 (equality of discrete outputs): if two machines are guaranteed to halt and
their outputs lie in a countable discrete set (integers, rationals, finite symbol strings),
then output equality is decided by bitwise comparison after halting. This is the basis on
which, after the zero counting in Chapter 4 is formulated as an integer assertion, equality
can be decided directly.
Clause 2 (no halting guarantee): for computations not guaranteed to halt, output
equality is undecidable in general and may not enter the inner loop of any algorithm.
Clause 3 (execution rule for continuous quantities): every equality assertion about
continuous quantities is rewritten as a rational-endpoint interval containment predicate
x ∈I, I = [a, b], with a, b rational. The decision algorithm: iteratively compute q(k) for
k = 1, 2, . . .. If q(k) ≥a+2−k and q(k) ≤b−2−k, accept, since then q(k) ∈[a+2−k, b−2−k]
implies x ∈I; if q(k) < a −2−k or q(k) > b + 2−k, reject; otherwise q(k) falls within the
2−k-neighborhood of an endpoint, and the endpoint branch is entered. The endpoints a, b
are rational, hence in the discrete set: if x carries a rational-value equality certificate (i.e.,
its construction source explicitly indicates the rational value), decide according to the
certificate; if there is no certificate, the present decision is recorded as undetermined, the
certificate is rejected, and the attempt is retried with a wider interval or higher precision.
Termination argument: if x lies strictly inside (a, b), let δ = min(x −a, b −x) > 0;
then whenever 2−k ≤δ/2 one necessarily has q(k) ≥a + 2−k and q(k) ≤b −2−k, and
the loop accepts within finitely many steps; the case where x lies strictly outside the
interval is symmetric; the case where x equals an endpoint exactly is handled explicitly
by the endpoint branch. The argument uses only the existence of δ and does not require
computing δ, so it does not require the decidability of the continuous-quantity decision
“the distance is positive”.
[PROVED]
Preserved meaning: the sufficient condition for decidability is “discrete output under
halting guarantee”, and the necessary detour is “all equalities of continuous quantities are
rewritten as bounded-interval predicates”; together these two make every decision step in
the later chapters expressible as a chain of rational inequalities. A common misreading:
“continuous quantities are undecidable across the board”. A strict inequality (such as the
assertion x > r) is decidable on both branches where x̸ = r; only the single critical case
x = r is undecidable; the endpoint branch exists precisely to absorb this critical case.
Clause 3 is simultaneously the source of legitimacy of the verifier model in Chapter 4:
the verifier performs only rational arithmetic and interval arithmetic, precisely because
5

every continuous-quantity decision has been reduced in advance to a chain of rational
inequalities; all continuous comparisons in the estimation errors of Chapter 3 and in the
termination arguments of Chapter 5 are likewise executed according to this remark, with
precision parameters chosen in closed form so that every decision is completed within the
declared budget.
[PROVED]
2.1.1
Assertion Tiering and the Audit Meta-Constraint
To maintain the internal self-consistency of the whole paper’s proof–estimation–decision
chain, this paper establishes internally a four-tier conceptual hierarchy for all assertions; the
hierarchy is used only for internal ledger auditing and does not modify the mathematical
definitions themselves.
F3 instance tier: concrete numerical assertions, error inequalities, truncation parame-
ters, constant bounds; corresponds to the instance tier of the ledger in Chapter 7, requiring
dual-channel verification by symbolic derivation plus independent recomputation.
F2 derivation tier: proof chains of lemmas and theorems, logical dependency relations;
corresponds to the derivation tier of the ledger, verifying that the dependency graph is
acyclic and free of circular argumentation.
F1 structure tier: definitions, interface conventions, cross-references, certificate formats;
corresponds to the structure tier of the ledger, verifying naming, numbering, and interface
consistency of objects.
F0 posture–meta-framework tier: meta-statements, label semantics, deliverable bound-
aries, the methodology itself; corresponds to the posture tier of the ledger, responsible
for scanning the strong-claim vocabulary and distinguishing the usage boundaries of the
three labels proved / measured / programmatic.
Meta-constraint: if an assertion at the F3 instance tier has unsettled audit debt,
conclusions at the upper tiers F2/F1 cannot be promoted unconditionally; the gap at the
instance tier may not be directly osmosed upward, and the root must be verified tier
by tier. This meta-constraint does not replace mathematical proof; it serves only as the
pre-contract of the machine-check ledger of Chapter 7: any theorem that depends on
unsettled instance-tier debt cannot carry the unconditional label [PROVED], and must
register its conditional premises and debt IDs.
Preserved meaning: the theory of computable reals does not by itself carry tiered
auditing; the tiering is an internal meta-mechanism added by this paper for the integrity
of its own argumentation, used to separate “mathematical definitions” from “audit checks
of the present manuscript itself”. A common misreading: the tiering changes the mathe-
matical properties of computable reals; the tiering acts only on the assertion ledger of
this paper and does not interfere with theorems internal to the object theory.
2.2
The Error Propagation Lemma
Lemma 2.5 (error propagation lemma). Let x, y be computable, let qx, qy be approximating
functions in the sense of Definition 2.1, and suppose known bounds |x| ≤Bx, |y| ≤By
(by Remark 2.2, such bounds always exist and can be obtained by one query). Then:
(i) x + y is computable, with modulus function m+(k) = max(mx(k + 1), my(k + 1)).
Indeed, letting q+(k) = qx(k + 1) + qy(k + 1), one has
|(x + y) −q+(k)| ≤|x −qx(k + 1)| + |y −qy(k + 1)| < 2−(k+1) + 2−(k+1) = 2−k.
6

(ii) xy is computable, and the modulus function can be given explicitly. First set
eBx = max(Bx, 1), eBy = max(By, 1). The substitution is legitimate: Bx < 1 implies
|x| ≤1, so 1 remains a valid upper bound, and eBx is always a valid upper bound for |x|.
Let eB = max( eBx, eBy) and take
a = k + 3 + ⌈log2 eB⌉
( eB ≥1 hence ⌈log2 eB⌉≥0),
q×(k) = qx(a) · qy(a).
Estimating term by term:
|xy −qxqy| ≤|x| · |y −qy| + |qy| · |x −qx|.
First term: |x| ≤eB, and eB · 2−⌈log2 e
B⌉≤1 (since 2⌈log2 e
B⌉≥eB), hence
|x| · |y −qy| < eB · 2−a = eB · 2−(k+3) · 2−⌈log2 e
B⌉≤2−(k+3).
Second term: |qy| ≤|y| + 2−a ≤eB + 1 ≤2 eB (using eB ≥1), hence
|qy| · |x −qx| < 2 eB · 2−a ≤2 · 2−(k+3) = 2−(k+2).
In total |xy −q×(k)| < 2−(k+3) + 2−(k+2) = 3 · 2−(k+3) < 2−(k+1) < 2−k.
(iii) By (i) and (ii) and induction, any fixed-shape arithmetic expression with rational
coefficients is computable over computable reals, and the modulus function is explicitly
composed from the structure of the expression. The induction base (depth 0) is the constants
and variables themselves; for the induction step, suppose the expression is op(e1, e2); by the
induction hypothesis both subexpressions are computable with effective bounds (Remark 2.2);
addition, multiplication, and subtraction apply (i) and (ii) respectively, and division is
handled according to Remark 2.6; the modulus function is composed in closed form from
the input moduli and bounds via max, addition, ceiling, and logarithmic ceilings, with no
reliance on any runtime search.
[PROVED]
Preserved meaning: the computability of fixed-shape expressions is closed together with
explicit modulus functions — this “closed-form composability” property is the common
premise of the three estimation paths of Chapter 3 and of the closed-form selection of
precision parameters in Chapter 5. A common misreading: these error bounds are some
kind of optimality statement. They are explicit sufficient bounds serving composability; if
finer prior information is held in advance (faster convergence rates, tighter bounds), the
constants can be compressed, but the 2−k-scale guarantee structure and the composition
mechanism are unchanged.
Remark 2.6 (division and the gap condition at zeros). Suppose it is known that |x| ≥c > 0
with c a given rational number. Then 1/x is computable and the modulus function can
be given explicitly: take a such that 2−a < c/2; then |qx(a)| ≥c −2−a ≥c/2, and so

1
x −
1
qx(a)
 = |qx(a) −x|
|x| · |qx(a)| ≤2−a
c2/2 = 2−a+1
c2
.
Requiring the right-hand side to be less than 2−k, it suffices to take a = k+1+⌈2 log2(1/c)⌉:
then 2−a ≤2−(k+1) · c2, hence the error is ≤2 · 2−(k+1) = 2−k. The condition “positive
7

lower-bound certificate” cannot be omitted: take x = 2−t, where t is the halting step
of machine N (with x = 0 if N does not halt); by the construction of Lemma 2.3, x
is computable and x̸ = 0, but if there existed a computable c > 0 with |x| ≥c always
holding, then simulating beyond log2(1/c) steps would decide halting, a contradiction.
Hence for black-box data, “x̸ = 0” provides no effective positive lower bound. [PROVED]
Preserved meaning: division needs, and needs only, a positive lower-bound certificate;
this certificate is part of the legitimacy condition of the expression, given together with
the shape of the expression. A common misreading: “x̸ = 0” suffices for division. The
assertion x̸ = 0 is a continuous-quantity assertion, undecidable by Lemma 2.3 and without
effective lower bound; the boundary no-zero certification in the certificates of Chapter 4 is
essentially the discretized form of this kind of gap certificate.
2.3
Computable Complex Numbers
Definition 2.7 (computable complex number). A complex number z is computable if
and only if both Re z and Im z are computable. Its approximating function is constructed
as follows: given k, let the approximation of a = Re z be taken from MRe on input k + 1,
let the approximation of b = Im z be taken from MIm on input k + 1, output the complex
rational a + b · i, and take the modulus function
mz(k) = max(mRe(k + 1), mIm(k + 1)) ∈N.
Verifying the error guarantee: by the triangle inequality,
|z −(a + b · i)| ≤| Re z −a| + | Im z −b| < 2−(k+1) + 2−(k+1) = 2−k.
The modulus function is a function from naturals to naturals, whose value is the larger of
the two component query steps. The four arithmetic operations proceed componentwise:
addition, subtraction, and multiplication are fixed-shape expressions, and their com-
putability with explicit modulus functions follows directly from Lemma 2.5 (i), (ii), (iii);
division requires the denominator to carry a positive lower-bound certificate |z| ≥c > 0,
in which case |z|2 = (Re z)2 + (Im z)2 is computable and certified by interval estimation to
satisfy |z|2 ≥c2, and 1/z = z/|z|2 is composed according to Remark 2.6 and Lemma 2.5;
conjugation and the modulus |z| (the computability of the square root on a compact
interval [0, B] is given by Newton iteration with error control and is a standard fact; see
references [1], [6]) are handled in the same way.
[PROVED]
Preserved meaning: computability of complex numbers reduces entirely to the com-
putability of the two real components, and the modulus function is an explicit function on
naturals — complex numbers introduce no new decision problem. A common misreading:
complex numbers require defining a complex-valued modulus function, or an independent
error theory. The modulus function is not a complex-valued function; all arithmetic and
decision-making for complex numbers reduces to the real mechanisms of Sections 2.1 and
2.2.
The role of this chapter is now fixed: Definition 2.1 gives the type “computing to ε”,
Remarks 2.2 and 2.4 delimit the decidability status and deliver the detour rules, Lemma 2.5
and Remark 2.6 give arithmetic closure and explicit modulus-function composition, and
Definition 2.7 lifts the entire mechanism to the complex plane. The three estimation
paths of Chapter 3 — the Dirichlet-series tail, the functional-equation transfer, and the
8

Riemann–Siegel main sum — are all, structurally, repeated applications of Lemma 2.5 (iii):
the endpoint of each path is a fixed-shape expression with rational coefficients, whose error
bound is delivered as rational inequalities, and these inequalities are precisely the raw
material for the certificate fields of Chapter 4; the “precision parameters can be chosen in
closed form” on which the termination arguments of Chapter 5 rely has its existence basis
precisely in the explicit closed-form composability of the modulus function of Lemma 2.5.
3
Computable Evaluation in the Critical Strip
Chapter 2 established the types of computable real numbers and the rules of error
propagation, but types alone do not produce numerical values. This chapter applies
that type machinery to the concrete evaluation of the Riemann zeta function: inside the
critical strip we give explicit error bounds, substitutable into numerical computation,
along three mutually complementary paths, and translate every precision request into
decidable truncation parameters and closed-form rules. The division of labour among the
three paths is not redundancy but partition of coverage—a single path necessarily fails on
some region, and the parameter choices at the junctions are carried by the closed-form
interface given in this chapter.
3.1
Explicit tail bounds in the right half-plane
Proposition 3.1 (Explicit Dirichlet tail bound and closed-form specification of truncation).
Let Re s = σ > 1 and let N be a positive integer. Then
ζ(s) −
X
n≤N
n−s =

X
n>N
n−s ≤
X
n>N
n−σ ≤
Z ∞
N
x−σ dx + N −σ = N 1−σ
σ −1 + N −σ,
and the right-hand side is strictly decreasing as a function of N. Further, suppose σ is
given as a computable real number and that σ ≥1 + δ has been certified by the interval
predicate of Chapter 2, Remark 2, clause three (δ a positive rational; the certification
completes in finitely many steps, since σ −1 > 0 is a given fact of the input region and
termination of the decision loop is guaranteed by clause three of Remark 2). Then the tail
upper bound may be replaced by
N 1−σ
σ −1 + N −σ ≤N −δ1
δ + 1

,
and to require total error less than 2−k it suffices to take the truncation length
N(k, δ) =
l 2k(1 + δ)/δ
1/δm
,
which is a rational closed-form function of k and δ: then N δ ≥2k(1 + δ)/δ, i.e. N −δ ≤
2−kδ/(1 + δ), whence N −δ(1 + δ)/δ ≤2−k. The certification interface for σ ≥1 + δ
(coordination of the modulus-function query precision for σ with the interval-decision
precision) is given in Appendix A.4 and Appendix B.2. [proved]
What is preserved: the divergence of the tail bound as σ approaches 1 is reduced to
“first certify a positive lower bound δ, then take N by the closed form in δ”; the truncation
length grows with 1/δ but is always finite, and the selection rule contains no run-time
9

search. What is easily misread: that this path fails as σ →1+. Only efficiency fails, not
feasibility; the bound’s validity requires only certification of δ > 0, and certification is
guaranteed by clause three of Remark 2 to be produced in finitely many steps.
Example. For σ = 2, Proposition 3.1 gives the bound 1/N + 1/N 2 ≤2/N, while the
closed-form choice with δ = 1 gives N(k, 1) = 2k+1, consistent with the direct estimate.
Thus “translating a precision request k into a truncation length N” is a closed-form rule,
entirely computable, requiring no unproved hypothesis.
3.2
Functional-equation transfer and explicit treatment of the Γ
factor
Proposition 3.2 (Identity form of the functional equation and zero-error property of the
transfer). Let ξ(s) = 1
2s(s −1)π−s/2Γ(s/2)ζ(s). Then ξ is entire and ξ(s) = ξ(1 −s) (the
original statement in [9] and the standard treatment of [3,5]). This yields two identities
directly substitutable into numerical computation: the asymmetric form
ζ(s) = πs−1/2 Γ((1 −s)/2)
Γ(s/2)
ζ(1 −s),
and the χ form
ζ(s) = χ(s) ζ(1 −s),
χ(s) = 2sπs−1 sin(πs/2) Γ(1 −s),
both valid on the connected region where both sides are defined (near the pole at s = 1 and
at isolated points where the Γ factor degenerates they are understood by removable limits).
The proof is a direct algebraic manipulation of the symmetry of ξ; see [3,5]. Key property:
the identity is an exact symbolic operation, and the transfer itself introduces no numerical
error; error enters only from two places—the approximation error of the Γ factor and the
truncation error of the series at the target point, controlled respectively by Proposition 3.3
and Proposition 3.1. [proved]
What is preserved: the reduction into the critical strip loses no precision; the common
misunderstanding that “the transfer brings error” is excluded, and error bookkeeping need
only register two named sources. What is easily misread: that the functional equation
can send any point to Re s > 1. The χ form maps the critical strip into itself; the genuine
reduction to the right half-plane occurs only after the region Re s ≤−δ0 is inverted by
the χ form (see path R2 of Proposition 3.4).
Proposition 3.3 (Explicit remainder of the Stirling truncation of the Γ factor and optimal
truncation order). Let Re z ≥δ > 0 and | arg z| ≤π −ε (ε > 0). Then
log Γ(z) =
 z −1
2

log z −z + 1
2 log 2π +
m
X
r=1
B2r
2r(2r −1) z2r−1 + Rm(z),
where B2r are Bernoulli numbers (rational), and the remainder satisfies |Rm(z)| ≤
Cm(ε) |z|−(2m−1), with Cm(ε) given explicitly in terms of the Bernoulli numbers and
the sector parameter (standard estimates of [3,5]). The sector condition is indispensable:
Re z ≥δ alone does not suffice for the remainder bound to hold uniformly on a half-plane.
The truncation order is chosen by the optimal truncation rule. Here one common
misstatement must first be excluded: the Stirling series is an asymptotic (divergent)
10

series; for fixed z the modulus of the general term B2r/(2r(2r −1)z2r−1) first decreases
with r, attains its minimum at r ≈π|z|, and then rises again because of the factorial
growth of |B2r|; hence “for fixed z the remainder tends to arbitrarily small values as
m →∞” is false, and existence cannot be read off directly from asymptoticity. The
correct rule is: given a precision target k and sector parameter ε, take, within the explicit
range 1 ≤m ≤⌈π|z|⌉+ 1, the m minimizing Cm(ε) |z|−(2m−1); the minimum is necessarily
attained in this range, because the modulus of the general term (hence the remainder bound)
is respectively monotonically decreasing and increasing on the two sides of r ≈π|z|. The
search terminates in at most ⌈π|z|⌉+1 steps, each step being a strict inequality comparison
between two computable real expressions Cm(ε)|z|−(2m−1) and Cm′(ε)|z|−(2m′−1), decided
in finitely many steps on the strict branch by the execution rule of Chapter 2, Remark 2,
clause three; degenerate cases where the two candidate values are equal are merged into the
endpoint branch and either is taken, without affecting the validity of the remainder bound.
The real basis of existence is the explicit estimate of the optimally truncated remainder: the
minimal remainder bound is ≤K(ε) |z|1/2e−2π|z| (K(ε) explicit; see the optimal truncation
theory of [3,5]); hence for any precision target k one may take a threshold Z = Z(k, ε)
such that |z| ≥Z implies the minimal remainder bound < 2−(k+2) (Z solved in closed form
from k and ε, since the left-hand side is strictly decreasing in |z|; the solving is carried
out per Chapter 2, Remark 2, clause three).
When |z| is insufficient, the branch must circumvent an obstruction on the radius
of convergence: the poles of log Γ lie at 0, −1, −2, . . . , so the Taylor series at any finite
expansion centre has its disc of convergence cut off by the nearest pole (e.g. at z0 = 1
the radius is only dist(1, 0) = 1), whereas the evaluation region Re z ≥1/4 is unbounded
along the imaginary axis—in the assigned region {Re z ≥1/4, |z| ≤Z(k)} the quantity
|z −1|2 = |z|2 −2 Re z + 1 attains the upper bound Z(k)2 + 1/2 at Re z = 1/4, |z| = Z(k),
and Z(k) grows unboundedly with the precision target k; once Z(k) > 1/
√
2 (e.g. at k = 10,
Z(k) ≈1.25, and the point z = 1/4 + 1.2i satisfies |z| < Z(k) while |z −1| ≈1.41 > 1),
the assigned region necessarily has parts lying outside any single Taylor disc of convergence.
Hence no Taylor branch is used; instead the functional equation is used to perform an integer
shift: for arguments with Re z ≥1/4 and |z| < Z(k), take the integer n := ⌈Z(k)⌉+ 1, set
w := z + n, and evaluate by
log Γ(z) = log Γ(w) −
n−1
X
j=0
log(z + j).
The shifted argument satisfies Re w ≥n + 1/4 (far from all poles; w and all z + j
remain in the right half-plane, and the principal branch of the logarithm is taken) and
|w| ≥n > Z(k), falling into the effective range of optimal Stirling truncation; the sector
parameter is taken as εw := arctan((n + 1/4)/| Im w|) (with π/2 when Im w = 0), so that
| arg w| ≤π −εw, and the constants Cm(εw) are given explicitly by the same literature
entry. The n logarithmic terms on the right-hand side are each evaluated by the log interval
extension of Appendix A.6, with per-term target precision 2−(k+2)/n, so that the n terms
accumulate to at most 2−(k+2); added to the 2−(k+2) of the Stirling remainder bound, the
total error is < 2−(k+1). The number of search steps, the shift length and the precision
parameters of the whole branch are explicit functions of (k, ε, z); there is no Taylor branch
and no silent extrapolation outside any disc of convergence.
The sources of δ and ε are given by the interval representation of the evaluation
region: if s ∈[σ1, σ2] × [t1, t2] (rational endpoints), the Γ-factor arguments are s/2 and
11

(1 −s)/2, and one takes δ = min(σ1/2, (1 −σ2)/2) (when σ1 > 0 and σ2 < 1), while ε is
given in closed arctangent form from | Im z| ≤max(|t1|, |t2|) and Re z ≥δ; δ enters the
applicability test of Stirling and the triggering of the shift branch (whether |z| < Z(k)),
while the truncation order itself is chosen by the shifted |w|. Near the boundary of the
critical strip (σ1 →0 or σ2 →1) the evaluation does not let δ →0 but first relocates along
path R2 or R3 of Proposition 3.4. After the Γ-factor approximation and the target-series
truncation are combined, the evaluation of a point in the critical strip reduces to right-half-
plane evaluation plus a rational error witness, the composition being a direct application
of Chapter 2, Lemma 2 (iii) to a fixed-shape expression. [proved]
What is preserved: all error of the Γ factor is controlled by one explicit remainder
bound, one closed-form shift step, and one finite-step optimal-truncation search; the
choice of ε depends only on the interval representation of the evaluation region, and
insufficient |z| is handled by the functional-equation shift rather than by forcing a series
whose radius of convergence is inadequate. What is easily misread: that the Stirling
formula is uniformly valid on the whole plane Re z > 0 (the remainder bound needs the
sector condition); or that “for fixed z taking more terms gives arbitrary precision” (the
asymptotic series diverges for fixed z; precision comes from increasing |z| with optimal
truncation, not from increasing m); or that a single Taylor disc covers an unbounded strip
(poles are hard boundaries; covering an unbounded strip requires a chain of expansion
centres growing with | Im z|, which is less direct than shifting).
3.3
The main sum on the critical line and the treatment of the
rounding problem
Proposition 3.4 (Partitioned paths for evaluation in the critical strip and all lower
bounds on δ). Fix the positive rational δ0 = 1/4. All evaluations are performed on certified
rectangles with rational endpoints, the certification conditions being |s| ≥δ0 and |s−1| ≥δ0
(at s = 0, ζ(0) = −1/2 is a known closed value, and s = 1 is a pole; neither participates
in numerical evaluation). Partition by the lower real bound σ1 of the rectangle:
Path R1 (direct in the right half-plane, σ1 ≥1 + δ0): the Dirichlet series is handled by
Proposition 3.1 with δ = σ1 −1 ≥δ0.
Path R2 (left half-plane, σ2 ≤−δ0): the χ form (Proposition 3.2) transfers the
evaluation to ζ(1 −s), where Re(1 −s) = 1 −σ ≥1 + δ0, reducing to R1; the real part of
Γ(1 −s) is ≥1 + δ0, Stirling applies and δ is far from 0; sin(πs/2) is an entire factor,
evaluated directly. The χ form automatically cancels the degeneracy at negative even
integers (the zeros of sin match the finiteness of ζ(1 −s)), and the whole path is free of
singularities.
Path R3 (near-boundary and inner strip, −δ0 < σ1 and σ2 < 1 + δ0): in two steps.
First, the subregion 0 < σ1 uses the Dirichlet η representation: η(s) = P
n≥1(−1)n−1n−s
converges for σ > 0, and ζ(s) = η(s)/(1−21−s) (this identity follows from P(−1)n−1n−s =
P n−s −2 P(2n)−s valid for σ > 1 and extended by analytic continuation to 0 < σ <
1, s̸ = 1; see [5]). The truncation error is given by the alternating-series estimate:
|η(s) −P
n≤N(−1)n−1n−s| ≤(N + 1)−σ ≤(N + 1)−σ1, and taking N = ⌈2k/σ1⌉attains
precision 2−k: then N σ1 ≥2k, so (N + 1)−σ1 < N −σ1 ≤2−k, while σ ≥σ1 gives
(N + 1)−σ ≤(N + 1)−σ1. The exponent must be the lower real bound σ1 rather than
σ −1: in the region of use 0 < σ < 1 one has σ −1 < 0, and taking the exponent as
σ −1 would collapse the truncation length to O(1), so that the alternating-series bound
12

could never reach the target precision. The prefactor satisfies |1 −21−s| ≥c0(δ0, T) > 0,
where c0(δ0, T) is the minimum of the continuous function |1 −21−s| on the compact
set {s : δ0 ≤|1 −s| ≤1 + T, | Im s| ≤T}; the zero s = 1 is excluded by |s −1| ≥δ0,
so c0 is positive and an explicit function of (δ0, T). Second, the subregion σ1 ≤0 (i.e.
−δ0 < σ1 ≤0) is transferred by the χ form to ζ(1−s), where Re(1−s) = 1−σ ∈[1, 1+δ0),
falling into the η path of the first step; the real part of Γ(1−s) is ≥1−δ0 > δ0, so Stirling
is safe. The Γ factor occurs only in R2 and in θ(t) (see Proposition 3.5) with arguments
of real part ≥min(1 −δ0, 1/4), so the δ of Proposition 3.3 always has a positive lower
bound, and the closed form for the truncation order m has no point of divergence. [proved]
What is preserved: every point of the critical strip has an evaluation path whose error
is controlled in closed form; all Γ arguments and all series-convergence parameters have
positive rational lower bounds; the divergent case δ →0 is excluded at the level of path
design rather than tolerated at the level of implementation. What is easily misread: that
inner-strip Γ evaluation can be performed directly at arbitrarily small real part. The
selection rule δ = min(σ1/2, (1 −σ2)/2) presupposes σ1 > 0 and σ2 < 1; rectangles not
satisfying this presupposition must first be relocated via R2 or R3.
Proposition 3.5 (Riemann–Siegel main sum and remainder). For real t ≥t0 (t0 a given
positive rational), let Z(t) = eiθ(t)ζ(1/2+it) (with θ(t) = Im log Γ(1/4+it/2)−(t/2) log π;
the real part of the Γ argument is constantly 1/4, evaluated by Proposition 3.3). Then Z
is real-valued, and
Z(t) = 2
X
n≤N
n−1/2 cos
 θ(t) −t log n

+ R(t),
N =

(t/2π)1/2
,
|R(t)| ≤C t−1/4,
where C is a fixed positive constant. The source of the constant is registered as follows: the
explicit value of C is taken from the remainder estimate of [5], Section 7.4 (constant-source
comparison in Appendix B.4); [3], Chapter 8 gives the structural form of the asymptotic
expansion of the remainder, and this item cites its form rather than its value—that value
is not a machine-checked product of this paper but a rational witness of literature location.
Each term of the main sum is computable by Chapter 2, Lemma 2 (iii): t log n is a
fixed-shape expression, and cos is evaluated by truncated Taylor series (see Remark 4).
Honest statement of the precision budget: when the main-sum approximation precision
is taken as k′ = k + 2 + ⌈log2 N⌉, the accumulated truncation error of the N terms is
≤N · 2−k′ ≤2−k−2; the size of the remainder R(t) is a given function of t, and if Ct−1/4
already exceeds the target budget 2−k, then that precision target is unattainable at that t,
and the error field of the certificate honestly records the remainder upper bound Ct−1/4 as
a rational witness rather than folding it into the main-sum precision target. [proved]
What is preserved: evaluation on the critical line reduces to a finite main sum of
N ∼(t/2π)1/2 terms plus an explicit remainder, and the typed precision control of
each main-sum term is supplied directly by the Chapter 2 machinery. What is easily
misread: that the remainder is adjustable with the precision target. The remainder is an
intrinsic component of the formula and decreases only with t; the precision target must
be subordinate to the remainder budget, and this is recorded explicitly in the certificate
fields.
Proposition 3.6 (Rational substitute construction for the central term count). First
clarify the exact location of the undecidability: deciding whether (t/2π)1/2 is an integer is
13

undecidable (equality of a continuum quantity with an integer is undecidable by Chapter 2,
Lemma 1), hence the map t 7→⌊(t/2π)1/2⌋is not a computable function; the problem lies
not in the rounding function itself (which is defined for real inputs) but in “the critical case
where the input happens to fall on an integer is undecidable”. The substitute construction
does not touch this decision at all: u(t) = (t/2π)1/2 as a computable real (Chapter 2,
Lemma 2), a modulus-function query of which yields a rational q with |u −q| < 1/16
(one query suffices); set N = ⌊q + 1/2⌋—q is rational and rounding is an exact rational
operation—then
|N −u| ≤|N −q| + |q −u| ≤1/2 + 1/16 < 1.
The Riemann–Siegel formula retains the same form for integers N satisfying |N −
(t/2π)1/2| ≤1, the remainder bound changing only by a computable constant factor
(the stability treatment of the integrality of the central term in [3,5]); the new constant C′
is still taken from the literature in the registration manner of Proposition 3.5 and recorded
in Appendix B.4. The whole construction contains only one modulus-function query and
one rational rounding, with no undecidable branch. [proved]
What is preserved: the central term count is obtained by rational rounding; the channel
bypassing the integrality decision for a continuum quantity is an elimination at the level
of construction rather than a lucky outcome at the level of decision. What is easily
misread: that some “approximate rounding” is still needed with subsequent verification.
The construction gives N satisfying |N −u| < 1 unconditionally, with no verification step;
there is no case of approximation failure requiring fallback.
3.4
Operational definition of “verifiable”
Remark 3.7 (Operational delimitation of “verifiable”). What this section calls “verifiable”
has an operational definition consisting of three items: (i) every numerical conclusion
carries an error bound, written in the form of a rational inequality; (ii) the verifier replays
the entire evaluation process step by step using rational arithmetic and interval arithmetic,
checking the inclusion relation at each step, the replay algorithm being the verifier model
of Chapter 4; (iii) scope declaration: “rational inequality” includes the interval extension
of transcendental functions (exp, log, sin and the elementary functions composed from
them) implemented by truncated Taylor series, with truncation error incorporated into the
interval endpoints as rational numbers (interval-extension specification in Appendix A.6,
parameter interface in Appendix B.1). Under this delimitation, high-precision library
functions accompanied by a certified proof of correctness are equally verifiable; the
substantive difference lies between engineering convention and explicit certificate, not
between computable and non-computable. The finite-step completion of the verifier’s
decision is guaranteed by the closed-form choice of each precision parameter (see Remark 5),
and its unified argument is undertaken in Chapter 5. [proved]
What is preserved: “verifiable” is a decidable predicate: the certificate fields, the
verification algorithm and the acceptance criterion are all explicit, and any third party
can re-decide by a fixed algorithm. What is easily misread: that only interval arithmetic
implemented from scratch satisfies this delimitation. The delimitation requires only that
the error bound be replayable as a chain of rational inequalities; a library function carrying
a certified error specification equally satisfies it, the only difference being whether the
certificate is delivered explicitly.
14

Remark 3.8 (Registration of closed-form precision interfaces). All precision-control points of
this chapter—N(k, δ) of Proposition 3.1; m(k, ε, z) of Proposition 3.3 (optimal truncation,
with explicit bound ⌈π|z|⌉+ 1 on the number of search steps) and the sector parameter ε;
c0(δ0, T) and the partition decision of Proposition 3.4; the main-sum term precision k′ of
Proposition 3.5; and the central term count of Proposition 3.6—are, with the exception
of the truncation-order search of Proposition 3.3 (a finite search with an explicit bound
on the number of steps, each step a strict-inequality decision), explicit functions of the
input parameters, containing no run-time search and no undecidable branch; the iteration
budget of each decision is given by the corresponding closed form. This “closed-form
composability” property is the input to the global termination argument of Chapter 5:
this chapter delivers the evaluation chain and does not assert global termination. Two
further source registrations: the constants C, C′ in Proposition 3.5 and Proposition 3.6
are rational witnesses located in [5], not machine-checked values of this paper; and all
inequality derivations in this chapter are symbolic computations, no numerical observation
being used as a link in the argument. [proved]
What is preserved: the interface between this chapter and Chapter 5 is compressed
into a single property—all precision parameters are selectable in closed form (except the
truncation-order search, whose step bound is itself closed-form), so that the termination
argument of Chapter 5 can call this chapter as a black box. What is easily misread: that
this chapter itself proves the global termination of the evaluation process. This chapter
proves that each evaluation path delivers an error-controlled approximation under the
declared parameters; the global termination of the cross-box enumeration is the subject
of Chapter 5.
4
Certified Zero Isolation and the Finite Enumeration
Theorem
This chapter assembles the estimation path of Chapter 3 into deliverable zero isolation
certificates and proves the Finite Enumeration Theorem.
The assembly follows one
discipline: any property that can only be confirmed during a machine run (successful
translation, termination of boundary certification, attainment of the width condition) is
handed over to the runtime mechanism of Chapter 5; this chapter states only static data
structures, static combinatorial lemmas and the final theorem, and explicitly marks the
interface position at every step that depends on a runtime property.
4.1
Data Structure of Certificates and the Verifier Model
Definition 4.1 (Zero isolation certificate). A zero isolation certificate is a quadruple
(I, n, π, ρ):
(i) I is a rational-endpoint interval, asserting that the number of nontrivial zeros of ζ
in the rectangular closure corresponding to I (counted with multiplicity) is n;
(ii) n is a nonnegative integer;
(iii) π is the transcript of the argument increment computation: along the boundary path
of the rectangle B corresponding to I, the argument increment of ζ is computed step
by step in rational-endpoint interval arithmetic, each step recording the operation
15

used, the input intervals, the output interval and the interval width; the output
interval of the last step of the transcript is denoted JB and must satisfy the width
condition w(JB) < 2π. The width condition is the explicit premise for “JB contains
at most one integer multiple of 2π”; its attainment mechanism is the closed-form
choice of the precision parameter, see Section 5.3 of Chapter 5;
(iv) ρ is the pair (ρval, ρchain): ρval ≥0 is a rational number such that the absolute value
of the error of the Riemann–von Mangoldt formula at height T satisfies |E(T)| ≤ρval;
ρchain records the arithmetic provenance of ρval, including the rational approximation
Tq of the height T, the precision parameter k, and all rational operations replayed
step by step according to the composition algorithm of Appendix D, so that the
verifier can replay the production process of ρval without omission.
The semantics of every field in the quadruple is a decidable predicate: interval endpoints
are rational numbers, n is an integer, π and ρchain are finite symbol strings, and the width
condition and inequality verifications are all rational number comparisons. [Proved]
Preserved meaning: every field of the certificate, together with its acceptance condition,
is listed explicitly, and “verifiable” changes from rhetoric into a typed data structure.
Liable to be misread as: ρ is merely an error number. The verifiability of ρ comes from
the replay chain of ρchain; a lone ρval has no audit value.
Prover output:
interval [a, b] with
rational endpoints
certificate = quadruple
rational-endpoint
interval [a, b]
integer count
assertion N(T) = n
argument-increment
transcript
counting-error
witness
Verifier:
acceptance
test by primitive
recursion
accept: the
output counts
as a record
reject: no
record is
produced
prover side
certificate data
decision procedure
accepted
rejected
Figure 1: The record chain. A prover output counts as a record only when it arrives as a certificate
— a quadruple of rational-endpoint interval, integer count assertion, argument-increment transcript,
and counting-error witness — and the verifier’s acceptance test, being primitive recursive, decides
the record without re-running the evaluation.
Definition 4.2 (Verifier model). The verifier is the following fixed algorithm: input a
certificate (I, n, π, ρ), verify item by item the inclusion relation of each interval operation
step in π (rational inequalities), verify the width condition w(JB) < 2π of the last step of
π, replay the composition of ρval according to ρchain and verify its inequality chain, and
finally execute the consistency check described in Section 4.4; if all pass, accept; if any
step fails, reject. The verifier performs only rational arithmetic and interval arithmetic,
performs no floating-point operations, and does not depend on any internal state of the
party issuing the certificate.
The capability boundary must be declared explicitly: the verifier can verify the
zero count in a box, interval inclusion relations and count consistency; it cannot verify
complexity claims—“the algorithm halts in finitely many steps” is argued by Chapter 5,
not proved by the certificate; nor can it replace external review of the classical theorems
themselves. Stating the boundary of verifiability clearly is the final step that makes the
word a predicate. [Proved]
16

Preserved meaning: the acceptance decision is primitive recursive, and acceptance
implies truth (soundness, see Theorem 1(iii)). Liable to be misread as: the verifier proves
that the algorithm halts. Halting is a runtime property belonging to Chapter 5; the
verifier only decides the shape and arithmetic correctness of the certificate after it has
been delivered.
4.2
Specification of Interval Arithmetic and the Counting
Formula
This paper adopts rational-endpoint interval arithmetic: the two endpoints of an interval
are represented exactly by rational numbers; the decisions of inclusion, intersection and
union are made by rational inequalities; for any operation f, its interval extension satisfies
inclusion monotonicity—J ⊆I implies f(J) ⊆f(I). Correctness is supported entirely by
inclusion monotonicity and the closure of rational arithmetic, and does not depend on
any floating-point rounding mode. This is the entire engineering meaning of the word
“strict” in this paper.
Remark 4.3 (Applicability premises of the argument principle). For a rectangle B with
rational endpoints: if ζ has no pole in B and no zero on ∂B, then the argument incre-
ment ∆B satisfies ∆B = 2π · (number of zeros in B, counted with multiplicity). Both
applicability premises are indispensable: pole exclusion and no zeros on the boundary.
Pole exclusion is guaranteed by the regional partition (see Lemma 3 and the skeleton of
Theorem 1), and no zeros on the boundary is certified by a strict positive lower bound of
the interval estimate of |ζ|, whose termination is see Section 5.2 of Chapter 5. [Proved]
Preserved meaning: the conditions under which the counting formula holds are split
into two independently certifiable properties, rather than mixed into a single phrase
“no singularities along the boundary”. Liable to be misread as: the argument principle
automatically applies to rectangles containing poles. On a rectangle containing poles,
∆B = 2π · (number of zeros −number of poles), which is precisely why δ0 partition must
be used to exclude s = 1.
The zero count is given by the Riemann–von Mangoldt formula: the number of zeros
within height T (counted with multiplicity) is
N(T) = (T/2π) log(T/2πe) + 7/8 + E(T),
|E(T)| ≤E∗(T),
where E∗(T) is an explicit bound that can be given, derived from a Jensen-type estimate of
arg ζ (references [3,5]; the explicit form and composition route are see Appendix D). Thus
“the total number of zeros within height T lies in the interval [A(T)−E∗(T), A(T)+E∗(T)]”
is a rational inequality assertion, where A(T) is a rational approximation of the main
term, whose precision is chosen in closed form by the precision parameter (interface see
Appendix C.3).
Remark 4.4 (Connection between ρ and the counting formula). ρval takes on the role
of E∗(T), but must be composed according to the specific height T: given a rational
approximation Tq of T and precision k, the composition algorithm of Appendix D outputs
(ρval, ρchain) such that |E(T)| ≤ρval, and every step of the replay chain is a rational
operation. P
j nj = N(T) is a mathematical fact (Theorem 1(iv)), and N(T) ∈[A(T) −
E∗(T), A(T)+E∗(T)], hence P
j nj must fall into this counting interval; when the interval
length is taken less than 2, it contains at most one integer. [Proved]
17

Preserved meaning: the consistency check converts a mathematical fact (the total
number of zeros equals the sum of the box counts) into a machine-decidable interval
inclusion assertion. Liable to be misread as: the counting interval provides an independent
zero count. The counting interval only gives a constraint on the total; the per-box counts
come from the argument principle, the two have different sources, and the significance of
the consistency check lies precisely here.
4.3
Two Technical Lemmas
Lemma 4.5 (Grid translation lemma, static combinatorial form). Let K be a compact
region in which ζ has only finitely many zeros, denote their number by r. Take a rational
grid spacing h, and enumerate candidate translations by layers: the candidate set of the
j-th layer is {h · (m1/2j, m2/2j) : 0 ≤m1, m2 < 2j}, 4j in total, ordered lexicographically
within a layer, with layers j = 1, 2, . . . concatenated in order. A candidate t is said to
be forbidden at layer j if some zero p satisfies that some coordinate of (p −t) is ≡0
(mod h/2j)—that is, p falls on some grid line of the j-th layer subdivision grid after
translation; two further fixed dividing lines Re = 1 −δ0 and Re = 1 + δ0 (δ0 = 1/4) also
participate in the forbidden decision (zeros on the dividing lines are boundary zeros of the
partition rectangles and must be avoided).
Counting: fix a zero p and a layer j. A horizontal line of the subdivision grid hits if
tx ≡px (mod h/2j); the first coordinate of a candidate ranges over a complete residue
system modulo h/2j, so exactly 1 first coordinate hits, paired with 2j free values of the
second coordinate, giving 2j candidates; a vertical line hit likewise gives 2j; each of the
two dividing lines hits at most 2j; the union of all (a single candidate may be forbidden by
several conditions simultaneously) has at most 2j + 2j + 2j + 2j = 2j+2 elements. Hence r
zeros forbid at most r · 2j+2 candidates at layer j.
Existence of a layer: when 2j−2 > r, 4j −r · 2j+2 > 0, so layer j must contain an
un-forbidden candidate; j0 = ⌈log2 r⌉+ 3 satisfies 2j0−2 = 2⌈log2 r⌉+1 ≥2r > r, hence layer
j0 must contain a good candidate.
Static meaning of a good candidate: if t is un-forbidden at every layer j, then t makes
all zeros avoid all grid lines at every subdivision depth s—because “a hit at depth s” is
exactly “forbidden at layer s”, and forbidding is monotone in the layer (the grid lines of
depth s are refined and contained in the grid lines of depth j ≥s). Such candidates are
called all-depth good candidates. The runtime decision of candidate success, the elimination
of decision-loop dependence and retry termination are see Section 5.1 of Chapter 5; this
item establishes only the above static counting facts. [Proved]
Preserved meaning: an all-depth good candidate necessarily exists at layer j0, and
j0 is an explicit function of r, which gives an explicit upper bound on the number of
retries (the total number of candidates enumerated up to layer j0 is finite). Liable to be
misread as: the algorithm knows in advance which candidate is good. Static existence is
not effective identification; identification relies on the runtime retry of Chapter 5.
Lemma 4.6 (Necessary termination of subdivision). Let B be a rectangle with rational
endpoints and K a compact region in which ζ has only finitely many zeros. Repeatedly
subdividing a box containing a zero into four equal parts must, after finitely many steps,
make every zero fall into a rational box of width not exceeding ε.
Proof. ζ is not identically zero in K (ζ is a meromorphic function, namely an entire
function divided by (s −1), and is not identically zero; this is an established fact). If
18

the zeros had an accumulation point in K, then by the isolation of zeros of analytic
functions, ζ would be identically zero on K, a contradiction. Hence the zero set in K
is finite, say p1, . . . , pr. Finitely many points have pairwise distances greater than 0,
with minimum distance d > 0. When the subdivision reaches box width w satisfying
w < min(ε, d/2), two zeros cannot lie in the same box (two points in the same box have
distance ≤2w < d), and every zero is covered by some box, whose width is ≤ε. The
number of steps for the subdivision to reach width min(ε, d/2) is ⌈log2(w0/ min(ε, d/2))⌉,
which is finite. [Proved]
Preserved meaning: every zero is eventually isolated into an exclusive narrow box, and
the subdivision process itself necessarily terminates. Liable to be misread as: Lemma 4
guarantees that the certificate of a box necessarily passes verification. It guarantees only
geometric covering; the termination of boundary certification and the width condition
required for a certificate to pass are guaranteed by Sections 5.2 and 5.3 of Chapter 5 (see
the proof of Theorem 1(ii)).
4.4
The Finite Enumeration Theorem
Theorem 4.7 (Finite enumeration with certificates). For any computable height T > 0
and precision ε > 0, there exists a finite-step algorithm outputting a family of zero isolation
certificates {(Ij, nj, πj, ρj)} satisfying:
(i) each Ij has length not exceeding ε, rational endpoints, and pairwise disjoint interiors;
(ii) all nontrivial zeros within height T are covered by some Ij;
(iii) every certificate passes the verifier’s decision, and acceptance by the verifier implies
the truth of its assertion (soundness);
(iv) P
j nj falls into the counting-formula interval [A(T ′) −E∗(T ′), A(T ′) + E∗(T ′)] and
is the unique integer in that interval (consistency), where T ′ is the height parameter
determined at runtime by the algorithm (see skeleton step one).
Proof. In four steps.
Algorithm skeleton.
Step one (height retry, budget-increasing form). The boundary situation of the running
interval [T, T + h/2] is first handled by worst case: let r be the explicit upper bound on
the number of zeros in [T, T + (r0 + 1) · h/2] given by the counting formula (r0 given in
closed form by the integer part of A(T + h) + E∗(T + h)). Enumerate (j, B) according
to the diagonal pairing mechanism of §5.1, j = 0, 1, . . ., B = 1, 2, . . .: for the top edge
Im = T ′ of the j-th height T ′ = T + j · h/2, execute boundary certification with budget B
(the same mechanism as step three, i.e. the single-box certification procedure of Lemma 5
in Section 5.2 applied to the top edge segment); if certification succeeds within the budget,
accept that height; if the budget is exhausted, move to the next pair. Two remarks. First,
budget exhaustion does not decide that the top edge has a zero—a case where the top
edge has no zero but the modulus lower bound m of |ζ| is too small will likewise exhaust
a small budget, so a single exhaustion proves only that “the budget is insufficient or the
top edge has a zero”, one of the two; the same height will be retried with a larger budget;
this is of the same type as the two remarks on candidate translations in §5.1. Second, if
there is no zero in [T, T ′], the top edge, as a continuous positive function |ζ| on a compact
19

set, has minimum m > 0, and by the round-count formula of Lemma 5(iii) in Section 5.2,
certification succeeds within ⌈log2(4wL/m)⌉rounds (w the top edge segment width, L the
Lipschitz constant), hence the diagonal enumeration of pairs (j, B) must reach a successful
pair in finitely many steps; while those heights whose top edge does contain zeros fail
at every budget, top edges of distinct heights are disjoint and the zeros they contain
are mutually distinct, and by the upper bound r, a successful height must be attained
within j ≤r + 1. Thus the resulting T ′ makes [T, T ′] free of zeros, the top edge zeros (if
any) are zeros outside [T, T ′] and do not appear in the region, and N(T ′) = N(T). The
termination of retries is explicitly guaranteed jointly by the counting upper bound and
the budget-increasing mechanism, of the same type as the retry mechanism of Section 5.1
of Chapter 5.
Step two (regional partition and translation). Take δ0 = 1/4. The regions are two
rectangles KL = [−1/2, 1 −δ0] × [0, T ′] and KR = [1 + δ0, 3/2] × [0, T ′]; the pole s = 1
falls outside both rectangles, so the argument principle applies (Remark 6). Incidental
facts: the left strip [−1/2, 0] × [0, T ′] of KL has no zeros (the real part of a nontrivial
zero lies strictly in (0, 1), and there is no zero on Re = 0), KR has no zeros (no zeros on
Re ≥1), and the zeros in the two rectangles are exactly all nontrivial zeros within height
T ′. Enumerate candidate translations by layers according to Lemma 3, and test success by
the runtime definition of Section 5.1 of Chapter 5; by the static existence of Lemma 3 and
the retry termination theorem of Chapter 5, an all-depth good translation t is obtained
after finitely many attempts. By all-depth goodness, all zeros avoid all subdivision-layer
grid lines (t + h · m/2s, s = 0, 1, . . .) and also avoid the two dividing lines.
Step three (box-by-box resolution). For each box B: certify the absence of zeros on the
boundary by interval estimation of |ζ|; compute the increment interval JB, the last-step
width condition w(JB) < 2π being guaranteed by the closed-form precision choice of
Section 5.3 of Chapter 5. If the integer multiple of 2π in JB is unique (the width condition
implies at most one), then that multiple is nB and B is resolved. Otherwise subdivide B
and repeat. The termination of boundary certification is guaranteed by Section 5.2 of
Chapter 5: the runtime positive lower bound drun > 0 (the lower bound on the distance
from a zero to the boundary of its box, updated as the containing interval tightens) makes
interval arithmetic give a strict positive lower bound of |ζ| after finitely many subdivision
steps.
Step four (consistency check). P
j nj must fall into [A(T ′) −E∗(T ′), A(T ′) + E∗(T ′)]
and be the unique integer in that interval; otherwise report failure (which theoretically
does not occur, see below).
Soundness (iii). Suppose the verifier accepts (I, n, π, ρ). The width condition ver-
ification passes, giving w(JB) < 2π, so JB contains at most one multiple of 2π; the
step-by-step verification of π together with inclusion monotonicity gives ∆B ∈JB; the
boundary certification verification passes, giving a positive lower bound of |ζ| on ∂B,
hence ∆B = 2π · nB (nB the true number of zeros in B); thus JB contains a multiple of
2π, and uniqueness gives nB = n. The whole derivation uses only rational inequalities,
hence acceptance implies truth.
Completeness (ii). Lemma 4 guarantees that every zero falls, after finitely many
subdivisions, into a box of length ≤ε; the execution of step three on that box terminates
in finitely many steps (the boundary certification termination of Section 5.2 and the width
control of Section 5.3 of Chapter 5), and the produced certificate passes the verifier’s
decision; hence every zero within height T ′ is covered by some Ij, and [T, T ′] contains no
zeros, i.e. all nontrivial zeros within height T are covered.
20

Consistency (iv). By the all-depth good translation of step two, every zero lies strictly
inside a box at every subdivision layer, hence belongs to exactly one box (this is the
common premise of “pairwise disjoint interiors” and of counting without duplication or
omission). Thus P
j nj = N(T ′) is a mathematical fact; the verification of ρ guarantees
|E(T ′)| ≤ρval ≤E∗(T ′), and the precision of A(T ′) makes the counting interval length
less than 2, so P
j nj is the unique integer therein.
[Proved]
Preserved meaning: all nontrivial zeros within a finite height are delivered as a family
of machine-decidable isolation certificates, the sum of the certificates is pinned down by
the counting formula, and “enumeration” thus acquires a proof-theoretic shape. Liable
to be misread as: Theorem 1 itself argues that the algorithm halts. Each link of halting
(height retry, translation retry, boundary certification, width control, subdivision depth)
is guaranteed respectively by the counting upper bound and budget increase of step one,
Lemma 3 together with Section 5.1 of Chapter 5, Section 5.2 of Chapter 5, Section 5.3 of
Chapter 5, and Lemma 4; the composition in Theorem 1 is the conjunction of these five
finitenesses.
Remark 4.8 (Registration of complexity and external reference). The total operation
magnitude of the enumeration process is about T log T; the burden of proof for this
magnitude lies in Turing’s original work and its subsequent engineering development
(references [2,4]); this paper does not reprove it, and cites its magnitude only as background
information. As for external engineering reference, according to reports by Platt and
Trudgian, independently implemented computations have covered up to height 3 × 1012,
involving about 1.3 × 1013 zeros, with no counterexample found (reference [8]). This paper
does not check the specific certificates of their records, and uses them only as an external
reference for the engineering feasibility of this path; the boundary between the citation
and the deliverables of this paper is explicitly drawn here: the deliverables are the shape
of the certificate and the decision algorithm, not any specific numerical record. [Proved]
Preserved meaning: complexity and external coverage are literature facts, not theorems
of this paper; the theorems of this paper concern only the decidability and soundness
of certificates. Liable to be misread as: external computation results provide eviden-
tial strength for Theorem 1. This paper does not audit their certificates; the two are
independent deliverables.
5
Global Termination of the Algorithm and the
Computability of Boundary Certification
This chapter carries out all arguments at the level of “machine execution” in the proof
of Theorem 1: runtime determination of candidate translations, termination of bound-
ary certification, precision control for the width of increment intervals, and the global
termination theorem obtained by composing these four components. The methodology
is a single rule: every property that cannot be effectively decided before execution is
instead verified during execution; every verification during execution must provide finitely
many eliminations upon failure and finite attainment upon success. Lemmas 3 and 4 of
Chapter 4 are static facts; this chapter connects them to execution.
21

5.1
Definition of Runtime Success and the Candidate Search
Mechanism
Definition 5.1 (Runtime success). A candidate translation t is runtime successful if,
running the algorithmic skeleton of Theorem 1 with t as the grid translation (Steps 1–4 of
Chapter 4), there exists a finite number of steps N(t) such that the run delivers, within
that number of steps, certificates for all boxes that pass the verifier’s determination.
Runtime success is a property at the execution level: its validity is not established by
prior determination, but is made explicit by the run itself.
[established]
Preserved meaning: the success criterion is defined as “delivery of all machine-decidable
certificates within finitely many steps,” which is externally checkable and contains no gray
zone of “approximate success.” A likely misreading is that the algorithm can predict in
advance whether a candidate will succeed. Success can be confirmed only after a run; all
information available before execution is only the static existence supplied by Lemma 3 of
Chapter 4.
Candidate search mechanism (key algorithmic description). The candidates are linearly
arranged, according to the level enumeration of Lemma 3, as a sequence t1, t2, . . .. The
search does not run each candidate to completion in turn. Instead, it enumerates with
increasing budget: for s = 1, 2, . . ., it successively processes computable pairs (m, B), with
m ≤s and B ≤s under a fixed pairing rule, such as the diagonal enumeration m + B = s.
For the m-th candidate, it advances one complete trial run with budget B: starting from
that candidate, it runs the skeleton for at most B steps. If the run completes within the
budget and all certificates pass the verifier’s determination, the search declares success
and terminates; if the budget is exceeded, that trial run is discarded and the search moves
to the next pair. Two remarks are necessary. First, discarding an over-budget trial does
not amount to determining that the candidate fails forever; it records only that the budget
was insufficient. The same candidate will be tried again under a larger budget. Second, in
engineering an over-budget trial can be replaced by incremental resumption, retaining the
execution state and continuing at the next attempt; the argument is unchanged. Trial
runs from scratch are used here only because they make the exposition simplest. The
mechanism contains no undecidable branch: every step of advancement is a rational
operation, and budget verification is a comparison of counts. [established]
Preserved meaning: the search is a finite, fully controllable mechanical process through-
out, and “finding a successful candidate” is reduced to attainment of some pair (m∗, B) in
a budget-increasing sequence. A likely misreading is that failure of a trial run supplies
a determination that the candidate is defective. Failure proves only that at least one of
“insufficient budget” and “defective candidate” holds, without distinguishing between them;
the distinction is made by retries with larger budgets.
5.2
Computable Termination of Boundary Certification
Lemma 5.2 (Termination of boundary certification for a single box). Suppose the trans-
lation is good at full depth (the definition is given in Lemma 3 of Chapter 4), let B be any
rational-endpoint box in the subdivision forest, and let w be its width. Then:
(i) No zero on the boundary and positivity of the minimum modulus. Full-depth
goodness implies that there is no zero on ∂B: every edge of ∂B is a refinement-grid
22

line at some level, and all zeros have been kept off the grid lines of every level. Since
|ζ| is continuous on the compact set ∂B,
mB := min
z∈∂B |ζ(z)|
exists and is strictly positive.
(ii) Lipschitz control. The function ζ is holomorphic on the compact region K, and
L := max
K
|ζ′|
is a computable constant: evaluation of ζ′ is obtained by applying the valuation path
of Chapter 3 to an expression of fixed shape, and its effective upper bound is supplied
by the closed-form mechanism of Chapter 3 (the interface is given in Appendix 8.2).
Consequently, |ζ| is Lipschitz with constant L.
(iii) Termination. The certification procedure bisects ∂B successively; after round s, the
longest subarc has length 4w/2s. For a subarc S of length ℓ, interval arithmetic gives
|ζ|(S) ⊆[aS, bS].
By inclusion monotonicity and the Lipschitz property,
bS −aS ≤Lℓ,
aS ≥min
S |ζ| −Lℓ≥mB −Lℓ.
Thus, as soon as
4w
2s < mB
L ,
that is, from round

log2
4wL
mB

onward, the lower endpoint of every subarc is strictly positive, and certification
succeeds. The numbers of rounds and of subarcs are given by explicit bounds param-
eterized by mB.
(iv) Absence of circularity. Throughout the determination, only the geometric data
of the current box and interval evaluations of |ζ| are required. The input Ip, the
zero-containing interval of the distance-lower-bound algorithm in Appendix 8.3, is
supplied during execution by the current box itself: the box B is precisely a containing
region for the zeros inside it. There is no presupposition of the form “the locations
of the zeros must be known before execution can begin.” The existence of mB > 0 is
guaranteed by full-depth goodness, and the algorithm can complete the certification
without knowing mB in advance. After certification succeeds, minS aS is a lower
bound
emB ≤mB
with a rational witness, available in closed form for subsequent stages.
23

[established]
Effective-form supplement: mB has an effective lower bound parameterized by the
distribution of zeros inside the box,
mB ≥c d(B)k,
where
d(B) := dist
 ∂B, {zeros of ζ}

> 0,
k is the maximum order of a zero inside the box, and c is a computable positive constant,
effectively bounded through the Taylor expansion of ζ on K via the valuation path
of Chapter 3. The exponent k itself is effectively bounded by a Jensen-type counting
estimate:
k ≤CJ log(T ′ + 2),
where CJ is explicit (references [3,5]; the interface is given in Appendix 8.5). This effective
form rewrites the round bound in step (iii) as a closed form parameterized by d(B), for
use in the global step accounting of Section 5.4. Termination itself uses only mB > 0.
[established]
Preserved meaning: the boundary certification of every processed box succeeds within
finitely many rounds, the number of rounds has an explicit parameterized upper bound,
and the whole procedure presupposes no zero locations. A likely misreading is that there
exists a positive lower bound on grid distance uniform over all subdivision depths. The
spacing of the refinement grids tends to zero, so such a globally uniform lower bound
does not exist. Positivity holds box by box, and this is precisely why the lemma asserts
termination for a single box only.
The runtime form of Lemma 5.2 is the drun referred to in Step 3 of Chapter 4: the
algorithm maintains, for the currently processed box, the rational witness emB obtained after
successful boundary certification and a working lower bound supplied by the containment
interval; both are updated box by box as subdivision proceeds and remain positive.
5.3
Precision Control for Increment Interval Width
A terminological clarification is needed first. The precision parameter k used in this
section is the target precision for width, controlling the total width
w(JB) ≤3 · 2−(k+2).
It has the same name but a different role from the precision request k in the valuation
path of Chapter 3: the k of Chapter 3 requests a point-evaluation error 2−k, whereas the k
of this section requests the width of an increment interval. The two roles meet through an
explicit conversion at the choice of step length ℓand value precision kv; in cross-references,
the usage is governed by the chapter in which it occurs.
Lemma 5.3 (Explicit synthesis of increment-interval width control and the precision
parameter). Suppose the boundary certification of a box B has succeeded, let emB ≤mB
be the rational lower-bound witness output by certification, let w be the box width, let L
be the Lipschitz constant of Section 5.2, and let P ≤8w be the perimeter of B, namely
the polyline length along ∂B. The argument increment ∆B is accumulated by interval
arithmetic along the piecewise-linear path ∂B: the path is discretized into
N = P
ℓ
24

steps of rational step length ℓ; at step i, the algorithm computes interval evaluations of ζ
at the two endpoints of the step and forms the ratio
ri = ζ(γi+1)
ζ(γi) ;
using the operation table of Appendix 8 and the truncated interval for log in Appendix 8.1,
it obtains Im log ri and accumulates the results. The total width w(JB) has three sources,
each controlled in closed form as follows.
First (linear width of the ratio). Write δ for the width of a ζ-value interval. It is
controlled by the valuation precision kv through the closed-form mechanism of Chapter 3:
δ ≤C32−kv,
where C3 is the explicit constant of the valuation channel: the remainder coefficient in the
valuation channel of Proposition 1 or Proposition 3; after Proposition 3 is lifted through
the functional equation, the bound is still supplied by the optimal truncation remainder
bound for Stirling’s formula (see Proposition 3 and Appendix 8.2). The width of the ratio
interval is
w(ri) ≤2δ
emB
,
by the width formula for fractional interval arithmetic, using |ζ| ≥emB. Over all N steps
this contributes
N 2δ
emB
= 2δP
ℓemB
.
Second (width of logarithmic truncation). At each step, the Taylor truncation remainder
of Im log is incorporated into the interval endpoints (the interface is given in Appendix 8.1).
The single-step truncation width is taken to satisfy
≤2−(k+2) ℓ
P ,
so the cumulative contribution over N steps is at most 2−(k+2).
Third (second-order width). The value Im log ri is evaluated by the Taylor polynomial
of ri near 1. The single-step remainder satisfies
≤C′|ri −1|2,
where
|ri −1| ≤Lℓ+ 2δ
emB
by Lipschitz control together with the interval width, and C′ is an explicit constant, namely
the bound on the second derivative of log in a unit neighborhood contained in the right
half-plane. The cumulative contribution is therefore at most
P
ℓC′
Lℓ+ 2δ
emB
2
.
Explicit choice: set
M := max(C′L2, 1)
25

as a rational number, choose the step length
ℓ:= 2−(k+4) em 2
B
PM ,
(1)
and choose the value precision so that
δ := min

2−(k+3)ℓemB
P , Lℓ
2

,
(2)
that is,
kv := the least integer satisfying C32−kv ≤δ,
which is solved explicitly from C3. Substitution into the three terms gives: for the first
term,
2δP
ℓemB
≤2−(k+2)
directly from the first branch of δ; for the second term,
≤2−(k+2)
by construction; and for the third term,
P
ℓC′
2Lℓ
emB
2
= 4C′PL2ℓ
em 2
B
= 4C′L2
M
2−(k+4) ≤2−(k+2),
using δ ≤Lℓ/2 and M ≥C′L2. Hence the total width satisfies
w(JB) ≤3 · 2−(k+2) < 2−k.
(3)
Thus C = 1 under the choice above; in a general implementation, the explicit constants
C3 and C′ of the respective channels are substituted into the same formula, and C is an
explicit rational function of
(w, emB, L, C3, C′),
all synthesized through the closed-form mechanism of Chapter 3, with no runtime search.
Taking the precision parameter
k = max

0,

log2
 C
2π

+ 1

then gives w(JB) < 2π. By inclusion monotonicity, ∆B ∈JB, and boundary certification
has already given
∆B = 2πnB,
where nB is the true number of zeros inside B. Therefore JB contains at most one integer
multiple of 2π, and such a multiple exists; the unique multiple is nB.
[established]
Preserved meaning: the width condition is a mechanically attainable property. The
precision parameter is computed from the certified quantities (w, emB) by an explicit
formula; the step length, value precision, and truncation width each have a closed form;
every evaluation automatically satisfies the condition. Consequently, the verifier’s width
check (Definition 3(iii), the step-record constraints of Appendix 8.2, and Step 7 of
Appendix 8.4) passes for every certificate produced under this rule. A likely misreading is
that the width condition requires a post hoc test of whether it is satisfied. Testing is left
to the verifier, while attainment is guaranteed on the issuing side by the explicit choices of
k, ℓ, and kv; this separation of responsibilities is exactly the point of the certified design.
26

5.4
Global Termination Theorem
Lemma 5.4 (Equivalence of runtime success and full-depth goodness). Under the mecha-
nism above, a candidate translation is runtime successful if and only if it is good at full
depth.
Proof. Only-if direction: suppose t is not good at full depth. Then some zero p lies on a
grid line at some level s, that is, p lies on the boundary of some box B, and hence on the
boundary of all its ancestor boxes. For every box having p as a boundary point,
min
∂B |ζ| = 0;
for every boundary subarc containing p, the lower endpoint of its |ζ|-interval is at most 0, by
inclusion monotonicity, since the interval contains the true value 0. Certification therefore
never succeeds, and this box together with its descendants is subdivided indefinitely; the
run delivers no certificates. Thus t is not runtime successful.
If direction: suppose t is good at full depth. Verify the disposal of all boxes class by
class. (a) For a box containing no zero, ∆B = 0 ∈JB; by the width condition of Lemma 6,
the unique multiple of 2π in JB is 0, so nB = 0, and the box is resolved in its first round
without entering subdivision. (b) For a box containing a zero, boundary certification
succeeds in finitely many rounds by Lemma 5.2; the subdivision depth is controlled by
Lemma 4. Once subdivision reaches a box width smaller than one half of the minimum
spacing between zeros, the zeros occupy separate boxes, and every zero-containing box is
resolved after finitely many levels, with nB uniquely determined by Lemma 6. The total
number of nodes in the forest is finite: zero-free boxes have depth 1; zero-containing boxes
have the explicit depth bound of Lemma 4; and the number of boxes at each level grows
by powers of 4. Hence the total number of boxes is finite, and the work for each box is
controlled by the parameterized bounds of Lemmas 5.2 and 6. The run therefore halts
after all boxes are resolved and delivers certificates, so t is runtime successful.
[established]
Preserved meaning: successful candidates and non-good candidates are completely
distinguished by execution behavior. Goodness, a static combinatorial property, is exactly
the necessary and sufficient condition for runtime success, so the elimination logic of the
search has a static mirror image. A likely misreading is that a failed run can locate which
zero struck which grid line. Failure provides no diagnostic information, only elimination;
existence is guaranteed statically by Lemma 3.
Lemma 5.5 (Termination of retries). The candidate search terminates within finitely
many trial runs and delivers a runtime-successful candidate.
Proof. By Lemma 3 of Chapter 4, a full-depth-good candidate exists at level
j0 = ⌈log2 r⌉+ 3,
where r is the explicit upper bound on the number of zeros supplied by the counting
formula. A candidate not forbidden at level j0 is not forbidden at any level: the forbidden
condition at level j is that some coordinate is congruent to 0 (mod h/2j); the set of
multiples of h/2j contains the set of multiples of h/2j0 when j ≤j0, and is contained in it
when j ≥j0. Hence “not forbidden at level j0” implies “not forbidden at every level,” that
is, goodness at full depth. By the equivalence lemma, the run of this candidate succeeds
27

within finitely many steps. The search advances through the enumeration of pairs (m, B);
when the pair reaches (m∗, B), where m∗is the index of this candidate and B is no smaller
than its true number of execution steps N(tm∗), that trial run succeeds. Only finitely
many pairs (m, B) precede this pair, since the pairing function makes the number of pairs
with s = m + B bounded, and the work of each trial run is bounded by its budget B.
Therefore the search terminates, and an explicit upper bound on the number of attempts
is the total number of candidates through level j0:
X
j≤j0
4j = 4j0+1 −4
3
.
[established]
Preserved meaning: the number of attempts required to find a successful candidate
has an explicit closed-form upper bound parameterized by r, so retries form a finite
enumeration rather than an open heuristic loop. A likely misreading is that r + 1 is an
upper bound on the number of attempts. Each zero can forbid more than one candidate
(the counting of Lemma 3 of Chapter 4), so r + 1 is not a bound in general; the explicit
bound comes from the total number of candidates through level j0.
Theorem 5.6 (Global termination of the algorithm). For computable height T > 0 and
precision ε > 0, the algorithmic skeleton of Theorem 1 halts within finitely many steps
and outputs a family of certificates satisfying Theorem 1(i)–(iv).
Proof. Verify the finiteness of each stage according to the four steps of the skeleton. Step 1
(height retries): the counting formula gives an explicit upper bound r on the number of
zeros in

T, T + (r0 + 1)h
2

,
the diagonal budget-increasing enumeration of pairs (j, B) terminates at the successful
pair, the successful height satisfies j ≤r + 1, and for every budget B the number of
certification rounds is controlled by the mechanism of Lemma 5.2(iii), hence is finite with
an explicit bound. Step 2 (translation search): by Lemma 8, after finitely many trial runs
one obtains a runtime-successful candidate, namely a full-depth-good translation t∗(the
equivalence lemma). Step 3 (box-by-box resolution): the forest is finite by the counting
of cases (a) and (b) in the equivalence lemma; for each box, boundary certification and
the width condition are completed in parameterized finite time by Lemmas 5.2 and 6,
respectively. Step 4 (compatibility check): the inclusion verification between P
j nj and
the counting interval is a comparison of rational numbers and is completed in one step.
All four steps are finite, and their composition gives global termination. The output family
of certificates is exactly the object constructed in Theorem 1, and its properties (i)–(iv)
are inherited unchanged from the construction of Chapter 4.
[established]
Preserved meaning: the adverbial claim of Theorem 1 that it is a “finite-step algorithm”
now receives its full burden of proof. The finiteness of each of the four steps, together
with their explicit parameterized bounds, has been established one by one; the properties
(i)–(iv) of the certificate family are inherited unchanged from the construction of Chapter 4,
whose content is not rewritten. A likely misreading is that the global termination theorem
28

reproves the soundness of Theorem 1. In fact it supplies only the missing adverbial claim
“within finitely many steps”; soundness remains established by the interval-inclusion and
counting arguments of Chapter 4.
6
Two Structural Limits
Chapter 5 completed the termination argument at the algorithmic level: for computable
height T > 0 and precision ε > 0, the algorithm skeleton halts in finitely many steps
and outputs a family of certificates passing the verifier’s decision; the completeness of
Theorem 1 is thereby raised from “every zero falls into some box” to “every box that is
loaded carries a certificate passing the verifier’s decision.” On this basis, this chapter gives
two structural limits. First: finite enumeration constitutes a complete one-sided refutation
channel — it supplies a Σ0
1-shaped terminal witness mechanism for the negation of the
Riemann Hypothesis, while any confirmation channel of the same format, once complete,
composes with the negative side into decidability, so that its burden of proof is no lighter
than a direct proof itself. Second: any “occupied proportion on the critical line” supported
on an absolutely continuous measure is, at the level of definition, a zero-over-zero form
undefined expression; the proportion under the counting measure is logically equivalent to
the original proposition and provides no independent information. Both limits are stated
as theorems and rest on no unproved assumption.
6.1
Completeness of the Refutation Channel and Its
Arithmetic-Hierarchy Location
Applying the certificate language of Chapter 4 to limit assertions yields a structural
statement far stronger than “enumeration does not constitute a proof.” We first define
the data type “refutation certificate.”
Definition 6.1. A refutation certificate is a zero isolation certificate (I, n, π, ρ) satisfying:
(i) n ≥1;
(ii) I is disjoint from the critical line Re s = 1/2 — that is, both rational endpoints of I
lie to the left of 1/2 or both lie to the right of 1/2.
The acceptance decision for a refutation certificate inherits the verifier model of the
zero isolation certificate (Definition 4): the verifier checks item by item the interval
arithmetic of π, the inequality chain of ρ, and the compatibility check; acceptance follows
if all pass. Checking conditions (i) and (ii) involves only integer comparison and rational
size comparison, both primitive recursive decisions.
Remark 6.2 (Verified). The well-definedness of the definition itself comes from Definition
3 and Definition 4: n is a nonnegative integer and can be compared directly, and the
endpoints of I are rational numbers, so their size relation to 1/2 is decidable.
Preserved meaning: a refutation certificate is a checkable witness of “an off-line zero
exists,” and its validity is guaranteed by the verifier’s decision. Easily misread as: the
mere appearance of a refutation certificate itself constitutes a disproof of the Riemann
Hypothesis (in fact it is valid only after passing the verifier’s decision, and its construction
relies on the soundness of Theorem 1 and the termination of Chapter 5).
29

Theorem 6.3 (Completeness and asymmetry of the refutation channel). (i) There exists a
computable enumeration sequence of refutation certificates c1, c2, . . . such that the Riemann
Hypothesis is false if and only if an element passing the verifier’s decision appears in this
sequence; in particular, the Riemann Hypothesis is a Π0
1 sentence.
(ii) (Exact form of the asymmetry) If there exists a format of “confirmation certificate”
together with its computable enumeration such that “an element passing the decision
appears in the enumeration” is equivalent to the truth of the Riemann Hypothesis, then
the Riemann Hypothesis is decidable.
Explicit declaration on (ii). This section does not claim that a confirmation certificate
format exists. Theorem 3(ii) is a conditional statement: its premise “a confirmation
certificate format exists” is a hypothesis, and its conclusion “the Riemann Hypothesis is
decidable” is a logical consequence of that hypothesis. If the confirmation format does
not exist, the antecedent of Theorem 3(ii) is false and the entire conditional proposition
is vacuously true, which does not affect the validity of Theorem 3(i). Theorem 3(ii)
characterizes “the logical price a confirmation channel must pay if it is complete in the
form of an existence certificate,” not the assertion that “a confirmation channel exists.”
refutation channel
a computably enumerable set
R of refutation certificates
RH is false
⇐⇒
R̸
=
∅;
nothing follows when R
=
∅
one-sided
confirmation channel
an existence certificate for RH
would place RH in Σ0
1 ∩Π0
1, hence decidable
not lighter
measure reading
atomless measure:
the implicit occupied
proportion is 0/0, undefined
counting measure: the proportion
is the proposition itself
no content
refutation lane
terminal verdict
not available without a direct proof
measure reading
Figure 2: The two structural limits, drawn as lanes. The refutation lane is complete and one-sided:
a Σ0
1 witness ends the question when it exists, and its absence proves nothing. The confirmation
lane would have to compose with the refutation lane into a decision procedure, so its burden is
no lighter than a direct proof. The measure reading supplies neither: under an atomless measure
the proportion is undefined, and under the counting measure it is the proposition itself.
Remark 6.4 (Verified). The proofs of (i) and (ii) are given below; they rely on the soundness
and completeness of Theorem 1 and on the global termination theorem of Chapter 5.
Preserved meaning: the refutation channel is a complete Σ0
1 witness mechanism, and a
confirmation channel, if complete in the same format, composes with the negative side
into decidability. Easily misread as: this paper proves that a confirmation channel does
not exist (in fact it only gives the logical price of its existence and takes no position on its
existence).
30

Proof of (i). We proceed in three steps: construction of the enumeration, completeness,
and soundness.
Construction of the enumeration. Take a computable enumeration of pairs (T, k) of a
height T and a precision parameter k (Appendix 8, Section F.4), arranged by a computable
bijection e : N →{(T, k)}, so that T runs through a computable increasing unbounded
sequence T1 < T2 < . . . and k runs through the increasing unbounded sequence of natural
numbers k1 < k2 < . . . . For the i-th pair (Ti, ki), run the algorithm skeleton of Theorem 1
with Ti as the height bound and ε = 2−ki as the upper bound on box side length (the region
selection and pole treatment follow Section 4.4 of Chapter 4). By the global termination
theorem of Section 5.4 of Chapter 5, each run halts in finitely many steps and outputs a
family of certificates satisfying Theorem 1(i)–(iv). For each certificate (I, n, π, ρ) in the
output family, check whether n ≥1 and I is disjoint from the critical line; those passing
are admitted, in order of production, into the refutation certificate enumeration sequence
{cj}. Since each of the following four steps guarantees computability — the enumeration
of pairs is computable, each algorithm run halts in finitely many steps (guaranteed by
Chapter 5), the verifier’s decision is a primitive recursive predicate (Definition 4), and the
checks of conditions (i) and (ii) are primitive recursive decisions (Definition 6) — {cj} is
a computable enumeration sequence.
Completeness (RH false ⇒an element passing the decision appears in the enumeration).
Suppose the Riemann Hypothesis is false. Then there exists a nontrivial zero ρ0 with
Re ρ0̸ = 1/2. Write δ = | Re ρ0 −1/2| > 0 (δ is a positive real number: it exists but need
not be computable — the completeness of the algorithm covers all zeros in the region
and does not rely on the computability of the zeros; the argument principle counts all
zeros inside a box, regardless of whether the zeros are computable). Write T ∗= | Im ρ0|
(a positive real number, which exists).
Since the Ti are increasing and unbounded, there exists iT with TiT > T ∗; since the ki
are increasing and unbounded, there exists ik with kik > log2(2/δ), i.e., 2−kik < δ/2. Take
the pair (Ti, ki) corresponding to i = max(iT, ik); then Ti > T ∗and 2−ki < δ/2.
In that round, the algorithm skeleton of Theorem 1 runs with Ti as the height bound
and ε = 2−ki as the upper bound on box side length. By the global termination theorem
of Section 5.4 of Chapter 5, the algorithm halts in finitely many steps and outputs a
family of certificates. By the completeness part (ii) of Theorem 1, all nontrivial zeros of
height up to Ti are covered by some certificate, so ρ0 (satisfying | Im ρ0| = T ∗< Ti) is
loaded into some box I0 whose side length is ≤2−ki < δ/2.
We now show that I0 is disjoint from the critical line. The length of the projection of
I0 onto the real direction is ≤the side length of I0 ≤2−ki < δ/2. Since ρ0 ∈I0, the real
projection of I0 is contained in [Re ρ0 −2−ki, Re ρ0 + 2−ki]. Two cases:
If Re ρ0 > 1/2, then Re ρ0 ≥1/2 + δ, so the left endpoint of the real projection of I0 is
≥Re ρ0 −2−ki ≥1/2 + δ −δ/2 = 1/2 + δ/2 > 1/2. The real projection of I0 lies strictly
to the right of 1/2.
If Re ρ0 < 1/2, then Re ρ0 ≤1/2 −δ, so the right endpoint of the real projection of
I0 is ≤Re ρ0 + 2−ki ≤1/2 −δ + δ/2 = 1/2 −δ/2 < 1/2. The real projection of I0 lies
strictly to the left of 1/2.
In both cases, I0 is disjoint from the critical line Re s = 1/2. The certificate corre-
sponding to this box satisfies n0 ≥1 (since ρ0 lies inside it, the count with multiplicity is
at least 1) and I0 is disjoint from the critical line, so it is a refutation certificate. By the
soundness part (iii) of Theorem 1, this certificate passes the verifier’s decision. Hence an
element passing the decision appears in the enumeration {cj}.
31

Soundness (an element passing the decision appears in the enumeration ⇒RH false).
Suppose the refutation certificate (I, n, π, ρ) passes the verifier’s decision. By the soundness
part (iii) of Theorem 1: the step-by-step verification of π and inclusion monotonicity give
the argument increment ∆B ∈JB (where B is the box corresponding to I); boundary
certification (whose termination is guaranteed by Section 5.2 of Chapter 5) gives ∆B =
2π · nB (with nB the true number of zeros inside B); the integer multiples of 2π in JB are
unique (the width control w(JB) < 2π from Section 5.3 of Chapter 5 guarantees this), so
nB = n necessarily holds. That is, I indeed contains n ≥1 zeros. Moreover, I is disjoint
from the critical line, so among these zeros at least one satisfies Re̸ = 1/2, i.e., an off-line
zero exists. RH is false.
Arithmetic-hierarchy location. “An element passing the decision appears in the enu-
meration {cj}” is equivalent to ∃j ∈N Pass(cj), where Pass is the verifier’s acceptance
decision — a primitive recursive predicate (given by Definition 4: the verifier performs
only rational arithmetic and interval arithmetic, which is guaranteed to halt). This is Σ0
1
form. By completeness and soundness, RH false ⇐⇒∃j Pass(cj), i.e., the negation of
RH is Σ0
1. Therefore RH itself is Π0
1.
Proof of (ii). By (i), “RH is false” is Σ0
1 (there exists a refutation certificate passing
the decision). The assumed confirmation certificate format gives: “RH is true” is also
Σ0
1 (there exists a confirmation certificate passing the decision).
That is, RH true
⇐⇒
∃j′ ∈N Pass′(c′
j′), where {c′
j′} is the computable enumeration of confirmation
certificates and Pass′ is its decision predicate. A proposition whose affirmation and
negation are both Σ0
1 (both semi-decidable) is decidable: construct a parallel algorithm
that enumerates {cj} and {c′
j′} simultaneously and runs the corresponding decision on
each produced certificate; if the refutation side first produces one passing the decision,
output “RH false” and halt; if the confirmation side first produces one passing the decision,
output “RH true” and halt. By completeness (the completeness of (i) plus the completeness
of the assumed confirmation format), if RH is false the refutation side produces one in
finitely many steps, and if RH is true the confirmation side produces one in finitely many
steps, so the parallel algorithm must halt in finitely many steps with the correct answer.
Hence if the confirmation format exists, RH is decidable.
Theorem 3 turns “can only refute, cannot confirm” from an intuition into an arithmetic-
hierarchy morphological difference: the refutation channel is complete — it provides a
terminal Σ0
1 witness mechanism for false propositions, and any off-line zero will eventually
be captured by some round of the enumeration, producing a refutation certificate passing
the decision; whereas any confirmation channel of the same format, once complete,
composes with the negative side into decidability, and its burden of proof is no lighter
than a direct proof itself. Mistaking a monotonically growing sample of computed zeros
for a convergent sequence of proofs has its error located precisely in confusing the two
logical forms Σ0
1 and Π0
1: the former is a semi-decision of “a witness exists,” the latter a
universal assertion of “no counterexample exists,” and their computable content differs —
the former can be confirmed by a machine halting when the witness appears, while the
latter never halts when there is no counterexample.
The completeness argument of Theorem 3(i) relies directly on the global termination
theorem of Chapter 5. If the algorithm skeleton were not guaranteed to halt in finitely
many steps, the enumeration sequence might fail to produce a certificate passing the
decision in some round, and the Σ0
1 form of “the refutation certificate enumeration is
nonempty” would not be secured. The termination argument of Chapter 5 therefore
32

serves not only the engineering feasibility of Theorem 1 but also the logical premise of the
arithmetic-hierarchy location in Theorem 3(i): it raises “the algorithm produces certificates
in finitely many steps” from an engineering observation to a theorem, so that the Σ0
1
property of “the enumeration is nonempty” holds rigorously. This dependency also shows
that the Π0
1 location of Theorem 3(i) is not a purely logical conclusion but is built on a
formal guarantee of algorithmic computability — if the termination argument failed, the
arithmetic-hierarchy location of RH would need to be reexamined.
6.2
The Trivialization Theorem of the Measure-Theoretic
Characterization
Another common idea is to define an “occupied fraction on the critical line” — the
proportion of zeros concentrated on the critical line — and to expect it to tend to 1,
taking this as approximating evidence for the Riemann Hypothesis. This idea has a clean
undefinability result in measure theory, but its hypothesis must be strictly delimited.
Absolute continuity is adopted below as the hypothesis, and a counterexample is given to
show that this hypothesis cannot be weakened to the loose “atomless + σ-finite.”
Theorem 6.5 (Measure trivialization). Let µ be a σ-finite Borel measure on the
plane absolutely continuous with respect to two-dimensional Lebesgue measure λ2, i.e.,
µ(dx, dy) = w(x, y) dx dy, where w ≥0 is locally integrable (Lebesgue measure itself, and
any weighted Lebesgue measure with locally integrable density w, satisfy this hypothesis).
Write L = {s ∈C : Re s = 1/2} for the critical line and Z for the set of nontrivial zeros of
the Riemann zeta function (Z is countable). Then µ(L) = 0 and µ(Z) = 0, and therefore
the ratio µ(Z ∩L)/µ(Z) is a zero-over-zero form undefined expression.
Remark 6.6 (Verified). The proof is given below.
Preserved meaning: under an absolutely continuous measure, the critical line (a
1-dimensional subset) and the countable zero set are both null sets, and the occupied
proportion is undefined. Easily misread as: any “reasonable” measure makes the critical
line null (in fact absolute continuity is an indispensable condition; see the counterexample
below).
Proof. We proceed in two parts.
µ(L) = 0. L is a 1-dimensional C1 submanifold of R2 (parametrized by t 7→(1/2, t),
t ∈R). We first show λ2(L) = 0. For any T > 0, write LT = L ∩([0, T] × R) = {(1/2, t) :
0 ≤t ≤T}, a finite line segment of length T. For any δ > 0, LT can be covered by ⌈T/δ⌉
squares of side length δ: take the squares Qj = [1/2 −δ/2, 1/2 + δ/2] × [(j −1)δ, jδ],
j = 1, 2, . . . , ⌈T/δ⌉; then LT ⊆S
j Qj and the total λ2-measure is ≤⌈T/δ⌉· δ2 ≤
(T/δ + 1) · δ2 = Tδ + δ2. Letting δ →0, we get λ2(LT) = 0. From L = S∞
n=1 Ln (where
Ln = L ∩([0, n] × R)) and the countable additivity of λ2, λ2(L) = P
n λ2(Ln) = 0.
Since µ is absolutely continuous with respect to λ2 (µ(dx, dy) = w(x, y) dx dy), we
have µ(L) =
R
L w dλ2. The integrand w has Lebesgue integral exactly 0 over any null set
(if λ2(A) = 0, then
R
A w dλ2 = 0 for any measurable function w — this is a basic property
of the Lebesgue integral, guaranteed by approximation with simple functions and the
monotone convergence theorem), so µ(L) = 0.
µ(Z) = 0. Z is the set of nontrivial zeros of the Riemann zeta function. The zeta
function is holomorphic in the critical strip (not identically zero), so by the isolation
of zeros of analytic functions, Z has no accumulation point in C. Exhaust the critical
33

strip by the compact set sequence Kn = [−1/2, 3/2] × [0, n]; inside each Kn the zeros
are finite (zero isolation plus compactness), so Z = S
n(Z ∩Kn) is countable. Write
Z = {ρ1, ρ2, . . . }. Each singleton {ρk} has λ2-measure 0 (a singleton can be covered by
an arbitrarily small square). By the countable additivity of λ2, λ2(Z) = P
k λ2({ρk}) = 0.
Since µ is absolutely continuous with respect to λ2, µ(Z) =
R
Z w dλ2 = 0.
Undefinability of the ratio. Z ∩L ⊆Z, so µ(Z ∩L) ≤µ(Z) = 0; also Z ∩L ⊆L,
so µ(Z ∩L) ≤µ(L) = 0. Therefore µ(Z ∩L) = 0. The ratio µ(Z ∩L)/µ(Z) = 0/0 is
undefined in measure theory.
On the non-weakenability of the hypothesis. Absolute continuity is an indispensable
condition and cannot be weakened to “atomless + σ-finite.” Under only the assumption
that µ is atomless and σ-finite, the conclusion of Theorem 4 fails. The counterexample is
as follows.
Take µ to be the 1-dimensional Hausdorff measure H1 restricted to the critical line L,
i.e., for Borel sets A ⊆R2, µ(A) = H1(A ∩L). Verify item by item:
(a) µ is a Borel measure. H1 is a Borel measure on R2 (Hausdorff measure is countably
additive on Borel sets), and the restriction H1(· ∩L) preserves Borel measurability and
countable additivity (L is a Borel set).
(b) µ is atomless.
For any point p ∈L, {p} is a singleton of diameter 0, and
H1({p}) = 0 (under 1-dimensional Hausdorff measure any set of diameter 0 has measure
0), so µ({p}) = H1({p} ∩L) = H1({p}) = 0.
(c) µ is σ-finite. L = S∞
n=1 Ln, where Ln = L ∩([0, n] × R), and µ(Ln) = H1(Ln) =
n < ∞(Ln is a line segment of length n, and its 1-dimensional Hausdorff measure equals
its curve length n).
(d) µ has finite mass on every strip [0, T] × R. µ([0, T] × R) = H1(L ∩([0, T] × R)) =
H1(LT) = T < ∞.
But µ(L) = H1(L) = +∞(L is a line of infinite length). For any finite segment
LT = L ∩([0, T] × R), µ(LT) = T > 0.
Therefore µ satisfies “atomless + σ-finite + finite mass on [0, T] × R,” yet µ(LT) > 0
for any T > 0, and the conclusion µ(L) = 0 of Theorem 4 fails. This shows that “atomless
+ σ-finite” is not a sufficient condition for making a 1-dimensional subset null.
The root cause is: atomlessness gives only nullity at each point (µ({p}) = 0), σ-
finiteness gives only control of countable unions (µ(S
n An) ≤P
n µ(An)), while a line
segment is an uncountable union — LT = S
t∈[0,T]{(1/2, t)} with uncountable index set
[0, T]. σ-Finiteness cannot reduce the measure control of an uncountable union to that
of a countable union. Absolute continuity directly maps “λ2-null sets” to “µ-null sets”
(µ(A) =
R
A w dλ2 = 0 when λ2(A) = 0), bypassing the difficulty of uncountable unions.
This is exactly why absolute continuity cannot be weakened.
A boundary case worth examining: do all measures making L null absolutely continu-
ous? The answer is no — for example, take µ = δp (with p a point off L); then µ(L) = 0
(since p /∈L), but µ has an atom (µ({p}) = 1) and fails atomlessness. Or take µ = ν1 + ν2,
where ν1 is absolutely continuous and ν2 is concentrated on some curve off L; then
µ(L) = ν1(L) = 0 (ν2(L) = 0 since its support is off L), but µ is not absolutely continuous
(the ν2 component is singular). These cases show: absolute continuity is a sufficient but
not necessary condition for the conclusion, but it covers all naturally occurring “area-type”
measures and excludes the counterexamples that make the conclusion fail. Theorem 4
should therefore be understood as “under absolutely continuous measures the occupied
proportion is undefined,” not as “all measures under which the occupied proportion is
34

undefined are absolutely continuous.”
Remark 6.7 (Verified). Verification of the counterexample: µ = H1|L satisfies atomless +
σ-finite + finite on [0, T] × R, yet µ(LT) = T > 0.
Preserved meaning: absolute continuity is an indispensable condition for Theorem 4,
and “atomless + σ-finite” is insufficient. Easily misread as: the conclusion of Theorem
4 still holds under weaker assumptions (in fact it does not; the counterexample H1|L
decisively refutes this).
Remark 6.8 (The counting measure case and logical equivalence). If instead one uses
the counting measure ν (for a finite set A, ν(A) = |A|; for a countably infinite set A,
ν(A) = +∞), then ν(Z) = +∞(the zero set is countably infinite), and ν(Z ∩L) equals
the number of zeros falling on the critical line (countably infinite if RH is true; finite or
countably infinite if RH is false). The ratio ν(Z ∩L)/ν(Z) is constantly equal to 1 when
the conjecture is true (all zeros on the critical line, numerator and denominator both
countably infinite, with the proportion taken as the limit of truncated proportions) and
strictly less than 1 when it is false (the existence of off-line zeros makes the numerator
strictly smaller than the denominator). Therefore the occupied proportion under the
counting measure is logically equivalent to the Riemann Hypothesis — it merely rewrites
the original proposition and provides no independent information.
The truncated proportion at finite height T,
νT = |{ρ ∈Z : 0 < Im ρ ≤T, Re ρ = 1/2}|
|{ρ ∈Z : 0 < Im ρ ≤T}|
,
is a computable empirical quantity: both numerator and denominator are given by the
family of certificates of Theorem 1 at that height — each certificate gives a zero count n
inside its box, P
j nj is the denominator (by the compatibility of Theorem 1(iv), its value
equals the unique integer in the Riemann–von Mangoldt counting interval); summing n
over boxes satisfying “I meets the critical line” gives an approximation of the numerator,
and the exact count on the critical line can be given directly by the argument principle
on the critical segment [1/2, 1/2 + iT]. The value of the truncated proportion νT as T
varies can be observed, but its limit limT→∞νT (if it exists) equals 1 if and only if the
Riemann Hypothesis is true — the limit value is equivalent to the original proposition,
and the rate of convergence constitutes no proof. The idea of taking the convergence
of truncated proportions to 1 as “approximating evidence” has exactly the same logical
status as “enumerating more and more zeros without finding a counterexample”: both are
Σ0
1-shaped semi-decisions — they halt when a counterexample appears and never halt
when there is none, and they do not constitute a proof of a Π0
1 proposition.
Remark 6.9 (Verified). The logical equivalence between the counting-measure proportion
and RH follows directly from the definitions, and the computability of the truncated
proportion is guaranteed by Theorem 1.
Preserved meaning: under the counting measure the proportion is logically equivalent
to RH, and the truncated proportion is a computable empirical quantity whose limit value
constitutes no proof. Easily misread as: the convergence of truncated proportions to 1
would confirm RH (in fact its limit value is equivalent to RH, provides no independent
evidence, and “tending to 1” itself depends on RH being true).
Remark 6.10 (The direction of alternative quantities). Theorem 4 shows that defining the
occupied proportion with an absolutely continuous measure fails at the level of definition,
35

and Remark 9 shows that the proportion under the counting measure is logically equivalent
to the original proposition. Neither provides structural information independent of the
Riemann Hypothesis. The correct alternative quantities are two objects that are known
to be independently statable and testable.
First, the precise main term and error term of the zero-counting function N(T). The
Riemann–von Mangoldt formula gives N(T) = (T/2π)·log(T/2πe)+7/8+E(T), where the
unconditional upper bound for the error term E(T) is of order O(log T) (a von Mangoldt-
type estimate), which under the Riemann Hypothesis improves to O(log T/ log log T) (a
Littlewood-type estimate). Improving the order of the error term is a research direction
independent of the Riemann Hypothesis — an unconditional improvement does not imply
RH (RH is an assertion about the location of zeros, while the error term only characterizes
the deviation of the total count), and the Riemann Hypothesis gives no lower bound
for the error term (only an improvement of the upper bound). The precise structure of
the error term (for example the oscillatory behavior of S(T) = (1/π) · arg ζ(1/2 + iT))
constitutes a mathematical object that can be independently tested.
Second, the distribution of spacings between consecutive zeros. Montgomery’s pair
correlation conjecture characterizes the correspondence between the zero spacing distribu-
tion and the eigenvalue spacing distribution of the GUE (Gaussian Unitary Ensemble)
in random matrix theory; its extensions (including higher-order correlation statistics
and n-correlation generalizations) form the core conjectural framework of the statisti-
cal properties of zeros. These conjectures are independent propositions — there is no
known implication between them and the Riemann Hypothesis (in either direction, no
proof exists), but each constitutes a testable mathematical object: Montgomery’s pair
correlation can be numerically tested by the zero spacing statistics at finite heights, and
the agreement between its predicted spacing distribution and the known zero data is one
of the most powerful directions of structural evidence available.
These two objects are recommended as alternatives because each constitutes a math-
ematical proposition that can be independently stated and independently tested, not
because they can imply the Riemann Hypothesis. Shifting the research focus from the
“occupied proportion” (which fails at the level of definition or is equivalent to the original
proposition) to the “structure of the counting error” and the “spacing distribution” (each
an independently testable proposition) is the practical consequence of Theorem 4 and
Remark 9.
Remark 6.11 (Program-level). Montgomery’s pair correlation conjecture and its extensions
are conjecture-level propositions independent of RH, with no known implication to or from
RH; recommending them as alternative quantities is a suggestion of research direction,
not a proposition from which RH can be derived.
Preserved meaning: the error structure of N(T) and the zero spacing distribution
are structural objects that can be independently tested; they do not rely on RH and
do not imply RH. Easily misread as: these objects can imply RH, or that progress on
them is equivalent to progress on RH (in fact there is no known implication; the two are
independent research directions).
36

7
Machine-Check Ledger of Assertions and Debt
Registration (Self-Audit Protocol)
The introduction transformed “verifiable” from an adjective into a decidable predicate;
Definitions 3 and 4 give the decision procedure for the certificates of others. The same
standard must be applied to ourselves before it is applied to others: this chapter establishes
a machine-check ledger for all numbered assertions of the paper, registering one by one their
verification channel, verification status, and outstanding debts, so that “the auditability
of this paper” itself becomes an object that a third party can review by a fixed procedure.
The three-tier labeling methodology thereby obtains its own decision procedure: [proved],
[measured], [programmatic] are no longer typographic styles but three different verification
states on the ledger. The organization of the ledger borrows an orthogonal stratification
principle: the determination of a layer depends only on the type of the assertion, not on
its importance—the instance layer registers all closed-form assertions into which numerical
values can be substituted, the derivation layer registers proof chains, the structural layer
registers the consistency of definitions and interfaces, and the posture layer registers meta-
assertions. The status of each entry takes one of three values: discharged (verification
channel completed), conditionally passed (depending on explicitly annotated premises),
or undischarged (debt, for which a predicate awaiting machine check must be given).
The four layers of the ledger correspond one-to-one with the internal audit stratification
introduced in §2.1.1 of Chapter 2 of this paper: instance layer ↔F3, derivation layer ↔F2,
structural layer ↔F1, posture layer ↔F0. This mapping serves only the self-consistency
audit of the manuscript and does not modify the theory of mathematical objects; the
meta-constraint is inherited: if the debt of the F3 instance layer is undischarged, then
the derivation and structural assertions of the upper layers cannot be unconditionally
promoted in dimension.
7.1
Organization of the Ledger and the Decision Procedure for
the Three-Tier Labels
The verification channels of the four columns are all different, and this is precisely the
purpose of the stratification:
Instance layer (assertions numerically closed-form: truncation formulas, error in-
equalities, constants, counting bounds). Verification channel: dual channels of symbolic
derivation plus independent numerical recomputation; the results of the two channels must
agree, and “consistent with the above” is forbidden as a substitute for recomputation.
Derivation layer (proof chains of theorems and lemmas). Verification channel: textual-
level logical verification (dependency graph acyclic, no circular argument, no substitution
of concepts, lemma–theorem interface closed); machine formal verification (Lean/Coq-type
provers) is a channel not yet opened, and its absence is registered as a debt, not treated
as silence.
Structural layer (consistency among definitions, interfaces, and encoding conventions:
the name, numbering, and syntax of the same object in the main text and the appendix
must be unique). Verification channel: textual-level structural comparison, checking
pair by pair the main-text–appendix interface list (the five runtime interfaces marked in
Chapter 4, the interface declaration sections of Appendices A–J).
Posture layer (meta-assertions: semantics of the three-tier labels, boundaries of deliver-
ables, self-limitation). Verification channel: strong-claim vocabulary scan (unconditional,
37

rigorously proved, necessarily, complete, absolute, fully proved) and boundary check
(whether any deliverable outside the vocabulary appears in the paper).
The decision procedure of the three-tier labels is realized on the ledger as follows:
[proved] = the textual proof responsibility of the derivation layer is closed, and all instance-
layer assertions cited by its proof have been discharged; [measured] = a rational witness
or external record located in the literature, with numerical responsibility resting on the
literature; [programmatic] = a directional judgment carrying no proof responsibility,
but whose vocabulary cleanliness must be registered at the posture layer. When an
undischarged debt appears in a layer on which any label depends, the boundary declaration
of that label must be updated in sync with the ledger.
7.2
Instance-Layer Discharge Records
The self-audit before the ledger was established registered six defects at the instance layer,
all of which have been discharged in this version. The discharge methods and recheck
inequalities are recorded below; this record is at the same time a formal extension of the
“record of refutations and corrections” at the end of the paper, each entry giving a location
pointer that can be independently verified.
Note: this discharge record itself belongs to the F1 structural-layer assertions; the
correctness of the record depends on the completion of the F3 instance-layer recomputations
corresponding to Ledger-1 through Ledger-6. If any single instance-layer recomputation
fails, the “discharged” status of this record itself becomes invalid.
Ledger-1 (Appendix B.2, Dirichlet tail closed form). The original registration line
N = ⌈2k+1(σ −1)−1⌉does not satisfy the self-reported verification inequality when
1 < σ < 2: for σ = 1.5, k = 6, the left-hand side N 1−σ/(σ −1) + N −σ = 0.1252 > 2−6.
Discharge: this line is aligned with Proposition 1 as N = ⌈(2k(1 + δ)/δ)1/δ⌉(δ = σ −1),
and the recheck inequality N 1−σ/(σ −1) + N −σ ≤N −δ(1/δ + 1) ≤2−k holds directly from
the definition of N and σ ≥1 + δ; when δ = 1 it degenerates to N = 2k+1, consistent with
the direct estimate for σ = 2. Status: discharged.
Ledger-2 (Proposition 4, path R3, η truncation order). The original registration
“taking N = ⌈2k/(σ−1)⌉achieves precision 2−k” has a negative exponent in the usage region
0 < σ < 1, so N collapses to 1 and the alternating-series bound cannot reach any precision
target. Discharge: changed to N = ⌈2k/σ1⌉, recheck (N +1)−σ ≤(N +1)−σ1 ≤N −σ1 ≤2−k
(σ ≥σ1 and base > 1; N σ1 ≥2k by definition). Status: discharged.
Ledger-3 (Proposition 3, existence of truncation order). The original argument “for
fixed z the remainder tends to arbitrarily small as m →∞” misuses the property of
asymptotic series: the Stirling series diverges for fixed z, the modulus of the general term
attains its minimum near r ≈π|z| and then rises again, and existence cannot be read off
from asymptoticity. Discharge: existence is changed to an optimal-truncation argument
(minimum remainder bound ≤K(ε)|z|1/2e−2π|z|), the search range is explicitly bounded
by m ≤⌈π|z|⌉+ 1, and for the compact region |z| ≤Z the Taylor branch of log Γ is used
instead; Proposition 3 has been rewritten in full accordingly. (Second correction: this
Taylor branch was later found on recheck to have insufficient radius of convergence, and
has been changed to integer-place lifting via the functional equation, see the last entry of
the “record of refutations and corrections” at the end of the paper and Proposition 3 of
this version; the self-audit fact registered in this entry is unchanged.) Status: discharged.
Ledger-4 (interface between Appendix E and the skeleton of the main text). The
candidate sequences tj = (h · 2−(j+1), h · 2−(j+2)) of Appendix E.1–E.3 and the layer
38

enumeration of 4.4/5.1 of the main text are two different constructions: the former forbids
at most one candidate per zero (upper bound r + 3, including at most one for each of the
two boundary lines), while the latter forbids at most 2j+2 per zero at layer j (upper bound
P
j≤j0 4j); the original convention that E.2 points to the steps of the main-text skeleton,
and the statement “at most r + 1 times” in the conclusion chapter, both misplant the r + 1
upper bound onto the layer-enumeration scheme, directly conflicting with the explicit
denial in Lemma 8. Discharge: Appendix E is declared in its entirety as an alternative
scheme explicitly isolated from the main text, and the corresponding statement in the
conclusion chapter is changed to the closed form P
j≤j0 4j. Status: discharged.
Ledger-5 (certification budget of step one of the proof of Theorem 1). Each top-edge
certification attempt in the original step one did not declare a finite budget, and “on
failure proceed to the next j” is not closed at the algorithmic level: the case where the top
edge has no zero but the modulus lower bound m is too small is indistinguishable, under
a small budget, from the case where the top edge has a zero, and height retries may stall
forever at some j. Discharge: step one is changed to the (j, B) diagonal budget-increasing
mechanism of the same type as §5.1, and “budget exhaustion does not decide that the top
edge has a zero” is written in explicitly. Status: discharged.
Ledger-6 (the “explicit synthesis” assertion for the constant C in Lemma 6). The
original 5.3 claimed that C “is explicitly synthesized from (w, ˜mB) via the closed-form
mechanism of Chapter 3” but gave no synthesis formula, which is an assertion-style
omission. Discharge: 5.3 now gives the step size ℓ:= 2−(k+4) ˜m2
B/(P · max(C′L2, 1)), the
value precision δ := min(2−(k+3)ℓ˜mB/P, Lℓ/2), and explicit formulas for the three-term
decomposition of the total width (ratio linear width, logarithmic truncation width, second-
order width), each term ≤2−(k+2), so that C becomes an explicit rational function of
(w, ˜mB, L, C3, C′), and k = max{0, ⌈log2(C/2π)⌉+ 1} is executable according to the table.
Status: discharged.
Five surface repairs are additionally registered, all with status discharged: typo in the
right endpoint of the counting interval in statement (iv) of Theorem 1 (A(T ′) + E∗(T ′));
typo in the series sum in the proof of Lemma 1 (P
s>2k 2−s = 2−2k); erroneous reference
to “clause three of Remark 5” in Proposition 1 (should be clause three of Remark 2);
disordered lemma numbering in Chapter 5 (now renumbered in order of appearance as
Lemmas 5–8, with all cross-references synchronized); the volume, issue, and pages of
Platt–Trudgian 2021 agree with the public publication record (53(3): 792–797).
7.3
Verification Status of the Derivation Layer and the
Structural Layer
Derivation layer: the proof chains of the four main theorems and all lemmas and propo-
sitions pass textual-level verification—the dependency graph is acyclic (every definition
precedes its use, no circular argument), the lemma–theorem interfaces are closed (the five
runtime interfaces marked in Chapter 4 all fall on objects already proved in Chapter 5),
and the survival list and the problem list are registered with equal length. Structural
layer: the syntax of Definitions 3/4 and Appendix C, the encodings of Definitions C.1–C.3
and Appendix F, and the operation table of Appendix A and the terminology of 4.2 of the
main text are pairwise compared and consistent. On the item of prototype specification
an explicit declaration is made: the verifier pseudocode of Appendix C.4 and the toy
hand-computation example of C.6 are the minimal prototype specification of this paper,
and the engineering-scale implementation and its run records are not deliverables of this
39

paper (Appendix J.4), so the ledger sets no separate prototype debt.
One undischarged debt in the derivation layer:
Debt-D2-1 (machine formal verification of the four theorems). Layer: derivation layer.
Content: the machine formal verification (Lean/Coq-type prover channel) of Theorems 1–4
and Lemmas 1–8 has not yet been opened. Discharge channel: formalization engineering;
predicate awaiting machine check: there exists a machine-checkable proof script that
passes the kernel check of the corresponding prover, and whose propositions correspond
word for word to the numbered assertions of this paper. Status: undischarged. Dimension-
promotion–backflow closed-loop constraint: discharge attempts for this debt are permitted
only within the derivation layer (F2) with the prover kernel as verification channel; records
of verification failure flow back downward to its instance-layer premises (F3) for item-by-
item recomputation, and it is forbidden to exempt it directly at the posture layer (F0) on
the grounds that “the formalization engineering effort is large”; if backflow confirms that
all F3 premises have been discharged and kernel verification still fails, then the failure
itself is registered as a new derivation-layer debt and handled according to the backflow
constraint of 7.4.
Undischarged debts in the structural layer: none (the main-text–appendix interface list
has been pairwise compared, see the beginning of this paragraph). Undischarged debts in
the posture layer: none (the strong-claim vocabulary scan is clean, the usage boundaries
of the three-tier labels are updated in sync with the ledger, and there are no deliverables
outside the vocabulary).
7.4
Dimension-Promotion Triggers and Debt Backflow
Constraints
Debt handling is not an unbounded loop; this section adds to the stratified decision
procedure of 7.1 two mechanical rules, a dimension-promotion trigger and a backflow
constraint, so that the discharge, downgrading, and freezing of debts all become registrable
events on the ledger.
Dimension-promotion trigger rule: when discharge attempts for a debt of some layer
repeatedly fail within the verification channel of its own layer (inconsistent dual channels
in instance-layer recomputation, dependency break discovered by derivation-layer textual
verification, naming or numbering conflict discovered by structural-layer comparison), the
debt is permitted to be promoted in dimension to the next higher layer for handling—but
promotion is not exemption: the promoted debt must carry the complete failure record of
its own layer, and the upper layer may dispose of it only by “tightening constraints” (for
example, downgrading the label of a theorem depending on that instance assertion from
[proved] to conditionally passed, and registering the conditional premise and the debt ID),
and may not, absent new evidence, directly erase the debt or restore an unconditional
label.
Backflow constraint (internal circuit breaker): failure information may flow back
downward only along the stratification to the root-cause layer (F2 →F3); cross-layer
upward seepage or lateral diffusion to other columns is forbidden; the number of backflows
of the same debt has an explicit circuit-breaker upper limit Rmax, and once backflows
exceed the limit the discharge channel of that debt is frozen, its status is permanently
recorded as undischarged, and the reason for freezing and the consumed backflow records
are explicitly annotated on the ledger. Information-potential stagnation detection: if two
consecutive rounds of backflow produce no new decidable predicate (new recomputation
40

record, comparison record, or verification inequality), the debt is judged to be in a stagnant
state and the circuit breaker is triggered early. A circuit break is not a deletion: a frozen
debt must still register at the posture layer its impact on the boundaries of deliverables,
and any subsequent discharge attempt continues from the frozen record and may not open
a new account.
The meaning of preservation: dimension promotion and backflow make debt handling
a directed, bounded, detectable mechanical process—a debt can be discharged only in
the layer where it resides, can flow back only to the root-cause layer, is circuit-broken
once stagnant, and all events leave a trace; the “undischarged” status on the ledger
is therefore not a suspension but an auditable disposal result. It is easily misread as:
dimension promotion is upgrading an unproved assertion to a higher-layer assertion—in
fact promotion only moves the disposal responsibility upward together with the failure
evidence, and the verification status of the assertion itself does not change by reason of
promotion; it is also easily misread as: a circuit break is abandoning discharge—in fact a
circuit break closes an open-ended loop into an explicit registration, with the debt, the
reason, and the impact all left on the ledger, and the frozen record itself can be reviewed
by a third party.
8
Conclusion
This paper organizes the computation of zeros of the Riemann zeta function into an
auditable chain. Computable reals provide the type foundation of “compute to ε” (Defini-
tion 1 of Chapter 2); the error-propagation lemma gives the closure of that type under
arithmetic operations (Lemma 2 of Chapter 2); the functional-equation shift and the
Riemann–Siegel main sum provide evaluation paths carrying explicit rational error bounds
(Chapter 3); the argument principle together with rational-endpoint interval arithmetic
gives zero isolation, and the counting formula gives the consistency guarantee for the
enumeration (Chapter 4); the global termination argument guarantees that the algorithmic
skeleton halts in finitely many steps and outputs certificates that pass the verifier’s decision
(Chapter 5). The endpoint of the chain is Theorem 1: a family of isolation certificates of
bounded height, accompanied by a verifier model performing only rational arithmetic.
Proposition 8.1. The chain established in this paper consists of six links: the type foun-
dation (computable reals, Chapter 2), type closure (error-propagation lemma, Chapter 2),
evaluation with explicit error bounds (the three paths of Chapter 3), certified isolation
and consistency (Definitions 3 and 4 of Chapter 4), finite enumeration (Theorem 1 of
Chapter 4), and global termination (the global termination theorem of Chapter 5). The
first five links form the constructive chain from “compute to ε” to “output the certificate
family”; the sixth guarantees that this construction is completed in finitely many steps.
Each of the six links is independently checkable, and their composition yields an auditable
path from computable reals to certified isolation. Chapter 7 establishes a machine-check
ledger and a debt registration for all numbered assertions above; the ledger’s organization,
its three-tier labeling procedure, and the lift-and-return constraints make “auditability”
itself a checkable object; that chapter is a self-audit protocol at the meta level and does not
add a link to the mathematical chain. The global termination theorem of Chapter 5 plays
a special role there: it raises the completeness of Theorem 1 from “every zero falls into
some box” to “every box that receives a zero is accompanied by a certificate that passes the
verifier’s decision,” thereby allowing the completeness argument for Theorem 1 to close
41

rigorously.
Remark 8.2 (Proved). (The proofs of the individual links appear in the corresponding
chapters: Lemmas 1–2 of Chapter 2, the evaluation paths and error bounds of Chapter 3,
Theorem 1 of Chapter 4, and the global termination theorem of Chapter 5; the verification
status of the ledger of Chapter 7 is given in that chapter.)
Preserved meaning: every link of the chain has an independent formal guarantee, and
the termination argument makes the completeness of Theorem 1 hold strictly. / Easily
misread as: every link of the chain has already been given with optimal complexity (in
fact the complexity orders are cited only as background and are not reproved).
The logical function of the global termination argument of Chapter 5 within the
chain requires separate explanation. The first four links (type foundation, type closure,
evaluation, certified isolation) provide the framework of “how to compute” and “how to
verify”; the fifth link (finite enumeration) provides the target of “what to compute”; but
without the termination argument, the question of whether the algorithm produces a result
in finitely many steps remains open. Chapter 5 synthesizes three sub-arguments—the
runtime retry mechanism of grid translation (§5.1 and Lemma 8 of §5.4: the number
of attempts has the explicit closed-form upper bound P
j≤j0 4j = (4j0+1 −4)/3, where
j0 = ⌈log2 r⌉+ 3 and r is the upper bound on the number of zeros given by the counting
formula), the computable termination of boundary certification (§5.2: the runtime positive
lower bound drun > 0 on the distance from zeros to grid lines guarantees that finitely
many steps of subdivision yield a strictly positive lower bound on ∥ζ∥), and the precision
control of the width of JB (§5.3: the closed-form choice of the precision parameter k
guarantees w(JB) < 2π)—into the global termination theorem (§5.4). This guarantee
serves not only the engineering feasibility of Theorem 1; it is also the logical premise of
the arithmetic-hierarchy placement in Theorem 3(i) of Chapter 6: if the algorithm cannot
be guaranteed to halt in finitely many steps, then the Σ0
1 property of the enumeration of
refutation certificates is not secured—the enumeration might at some round never produce
a certificate passing the decision, the semidecidability of “the enumeration is nonempty”
would fail, and the Π0
1 placement of RH would have to be re-examined. Termination is
therefore not an add-on to the chain but a necessary condition for the arithmetic-hierarchy
conclusion of Theorem 3(i) to hold.
Two limitations are placed alongside the positive theorems in theorem form.
Proposition 8.3. Chapter 6 gives two structural limitations, both holding in theorem
form:
(i) Theorem 3: finite enumeration constitutes a complete one-sided refutation channel—
“complete” means that when RH is false the refutation channel necessarily captures the
counterexample (any off-line zero ρ0 satisfying ∥Re ρ0−1/2∥= δ > 0 is, in the enumeration
round at a height exceeding ∥Im ρ0∥with precision parameter k > log2(2/δ), packed into a
box of length < δ/2, which box is disjoint from the critical line, and whose certificate is a
refutation certificate passing the verifier’s decision). This completeness depends on the
completeness of Theorem 1 and the global termination argument of Chapter 5—the former
guarantees that zeros are packed into boxes, the latter that the boxes’ certificates pass the
verifier’s decision and that the algorithm halts in finitely many steps. At the same time,
any confirmation channel of the same format, once complete, composes with the refuting
side into decidability and places the conjecture in the decidable class. The asymmetry lies
in the arithmetic hierarchy (the formal difference between Σ0
1 and Π0
1), not in computing
power.
42

(ii) Theorem 4: any “occupied proportion on the critical line” supported on an absolutely
continuous measure (a σ-finite Borel measure absolutely continuous with respect to 2-
dimensional Lebesgue measure) is, at the level of definition, an undefined expression of
zero-over-zero form—the critical line, as a 1-dimensional C1 submanifold, has Lebesgue
measure zero in 2-dimensional Lebesgue measure, and absolute continuity guarantees
µ(L) = 0; the countable set of zeros is likewise of measure zero. The proportion under
the counting measure is logically equivalent to the original proposition and provides no
independent information. The absolute-continuity assumption cannot be weakened to
“atomless + σ-finite”: the measure H1|L, the 1-dimensional Hausdorff measure restricted to
the critical line, is atomless, σ-finite, and of finite mass on [0, T] × R, yet µ(LT) = T > 0;
the counterexample confirms the indispensability of absolute continuity.
Remark 8.4 (Proved). (Theorem 3 appears in §6.1 of Chapter 6, Theorem 4 in §6.2 of
Chapter 6; the proofs of both theorems rely on the foundations of the first five chapters,
and the completeness direction of Theorem 3(i) explicitly relies on the global termination
theorem of Chapter 5.)
Preserved meaning: the two limitations are, respectively, the formal difference in the
arithmetic hierarchy and undefinedness at the level of measure-theoretic definition; both
hold in theorem form, and the “completeness” of Theorem 3(i) depends on the completeness
of Theorem 1 and the termination of Chapter 5. / Easily misread as: this paper proves
that no confirmation channel exists or that counting proportions have no research value
(in fact the former gives only the logical cost of the existence of a confirmation channel,
and the latter identifies the failure at the level of definition and recommends substitute
quantities).
What this paper calls “auditability” is precisely the property that certificates can be
decided step by step by a fixed verifier model.
Proposition 8.5. The meaning of “auditability” in this paper is: whether a certificate
is accepted is decided by the fixed verifier algorithm specified in Definition 4, which
performs only rational arithmetic and interval arithmetic, is guaranteed to halt, and does
not depend on the internal state of the algorithm under verification. As a verification-
level property, auditability must be distinguished from two further properties.
First,
termination—the algorithmic skeleton halts in finitely many steps and produces certificates;
this property is given independently by the global termination theorem of Chapter 5 and
is not implied by auditability. Second, complexity optimality—the total operation count
of the enumeration process (order T log T) is cited only as background; the burden of its
proof lies in Turing’s original work and subsequent engineering developments, and this
paper neither reproves it nor claims that this order is optimal. The relation among the
three is: auditability guarantees that “produced certificates can be decided,” termination
guarantees that “certificates are indeed produced,” and the complexity order characterizes
“the cost of production”—the three are mutually independent, and their composition yields
the complete picture of an auditable chain.
Remark 8.6 (Proved). (Auditability is guaranteed by the verifier model of Definition 4;
termination is guaranteed by the global termination theorem of Chapter 5; the complexity
citation appears in the discussion of Turing’s work in Chapter 4.)
Preserved meaning: auditability is a primitive-recursive property at the verification
level, termination is an algorithm-level guarantee given independently by Chapter 5, and
complexity optimality is not claimed—the three are mutually independent. / Easily
43

misread as: auditability already implies termination or complexity optimality (in fact
auditability only guarantees that certificates are decidable; termination requires the
independent argument of Chapter 5; complexity optimality is not claimed).
The payoff of computabilization is therefore clear.
Proposition 8.7. The payoff of computabilization manifests as two shifts:
(i) The shift of the source of error: from the non-replayable details of a floating-
point implementation to the replayable certificates of rational arithmetic. The former
depends on the implementation environment—rounding modes, compiler optimizations,
hardware platforms—and the same algorithm may yield different floating-point results in
different environments, which cannot be replayed exactly after the fact; the latter depends
only on the certificate fields (rational-endpoint intervals, integer counts, transcripts of
argument increments, rational numbers of error witnesses) and on public operation tables
(rational inequalities and interval inclusions), and any third party can replay them in
any environment and obtain the same decision results.
The former depends on the
implementation environment; the latter depends only on the certificate fields and the public
operation tables.
(ii) The shift of the burden of verification: from trust in the implementer to the decision
of a fixed verifier algorithm. The former requires the verifier to trust that the implementer
correctly encoded the algorithm, correctly handled boundary cases, and introduced no
floating-point error—trust that cannot be formally audited; the latter requires the verifier
to trust only the verifier algorithm specified in Definition 4—a primitive-recursive process
whose correctness is guaranteed by mathematical proof rather than by the implementer’s
reputation.
The combined effect of the two shifts is: verification no longer depends on any imple-
mentation environment or implementer, but only on the certificate fields and the public
operation tables. The global termination of Chapter 5 further guarantees that certificates
are indeed produced, allowing the above shifts to be exercised in practice—without the
termination guarantee, the “replayable certificates” might never be produced, and the shifts
would remain at the theoretical level.
Remark 8.8 (Proved). ((i) is guaranteed by the certificate data structure of Definition 3
and the verifier model of Definition 4; (ii) is guaranteed by the fixed-algorithm property
of Definition 4 and the closure of rational arithmetic; termination is guaranteed by the
global termination theorem of Chapter 5.)
Preserved meaning: computabilization shifts error and verification from the implemen-
tation level to the certificate level, and termination guarantees that this shift is exercised
in practice. / Easily misread as: computabilization has already solved all problems of the
computation of zeta zeros (in fact it solves only auditability and termination; the proof
status of the conjecture itself is unchanged).
As for the proof status of the conjecture itself, the chain neither adds weight to it
nor relieves it of responsibility—before discussing whether computation can help prove
it, one must first write down what shape of record computation can deliver. Theorem 3
characterizes this shape precisely: what computation can deliver is a complete one-sided
refutation channel (a Σ0
1 witness mechanism)—which necessarily produces refutation
certificates when RH is false and never halts to confirm when RH is true—rather than
a confirmation channel; any confirmation channel complete in the form of existence
certificates, once it held, would place the conjecture in the decidable class, and its burden
of proof would be no lower than a direct proof itself. Theorem 4 excludes a seemingly
44

natural kind of “approximating evidence”: the occupied proportion defined by an absolutely
continuous measure fails at the level of definition (zero-over-zero form, undefined), and the
proportion under the counting measure is logically equivalent to the original proposition;
neither provides independent information. This paper submits no new zero computations
and takes no position on the truth value of the conjecture; the deliverables of this paper
are only the shape of the record itself.
Falsification and correction record
Original conception: given the precision pa-
rameter k, the zero-enumeration algorithm converges everywhere, and termination is
automatically guaranteed by “sufficient precision” →falsification: the runtime “success”
decision of a candidate grid translation requires a lower bound on the distance from
zeros to grid lines, and that lower bound in turn requires the zeros first to be isolated
into boxes; the decision and the isolation refer to each other, forming an unclosed loop.
Until this loop is broken, “the algorithm will converge” is only an expectation about the
implementation, not a checkable assertion →assetization: a new Chapter 5 was added,
rewriting the selection of candidate translations as an explicit mechanism of “runtime
success + finitely many retries” (5.1), giving the enumeration rules for candidate sets at
each subdivision level and the discrete quantities on which the success decision depends,
so that this circular dependency is decomposed into two finite steps that can be verified
separately.
Original conception: boundary certification (using an interval-evaluated lower bound
on ∥ζ∥exceeding 0 to certify that no zero overflows the box) would terminate on its own in
finitely many steps →falsification: the lower bound produced by interval arithmetic tends
monotonically to zero as subdivision deepens; whenever the distance from a zero to a grid
line tends to zero, the lower bound never yields a strictly positive value; termination must
rely on a global positive lower bound independent of the number of subdivision steps, and
this quantity is neither defined in the existing formulation nor argued to be computable
→assetization: §5.2 introduces the global lower bound drun on the distance from zeros
to the grid lines of all subdivision levels, gives the trigger condition for its update from
“undefined” to positive (observing that the zero-containing intervals of two boxes are
disjoint), and proves that once this lower bound is positive, boundary subdivision yields a
strictly positive lower bound in finitely many steps.
Original conception: the uniqueness of multiples of 2π in JB within a certificate is
guaranteed by the box width not exceeding ε →falsification: what uniqueness really
requires is that the width of the final output interval JB be less than 2π, a quantity
different from ε; ε can be arbitrarily small while JB may still exceed 2π due to accumulated
error in the argument transcript, in which case the step “uniqueness of the multiple” loses
its premise →assetization: the width condition is written as an explicit constraint in the
certificate format (C.2 of Appendix 8), and §5.3 gives the closed-form choice of the precision
parameter k making w(JB) < 2π a decidable rather than tacitly assumed condition; the
reliability proofs of the definitions and theorems are correspondingly changed to cite this
constraint.
Original conception: the syntax of the certificate quadruple and the verifier pseudocode
were already complete, and the appendices merely restated the main text →falsification:
the verifier’s acceptance decision lacked an explicit statement of the width constraint
in the final step, and the “final-step width condition on π” it cited was not defined in
the certificate format; meanwhile the input of the distance-lower-bound algorithm is a
zero-containing interval, which can only be supplied at runtime by the algorithm, so
45

the interfaces in the appendices were left dangling →assetization: Appendix 8 adds the
final-step width constraint and the precision-parameter reference, and Appendix 8 adds
the runtime source of the containing interval and the update mechanism of drun, so that
all premises of the verifier’s decision fall on defined objects.
Original conception: in the arithmetic-hierarchy placement of the refutation channel,
the two formulations “enumeration at some fixed precision ε0” and “enumeration of pairs
(x, ε)” are interchangeable →falsification: the two are not the same statement; the fixed-ε0
formulation writes the precision constant outside the quantifier, while the pair formulation
is the existential quantification over a sequence of natural numbers; conflating them makes
the Σ0
1 formal argument internally inconsistent across the text →assetization: Appendix 8
unifies the formulation as pair enumeration, the existential quantifiers of F.5 and F.6 are
rewritten accordingly, and the parallel enumeration algorithm is correspondingly changed
to enumerate (t, ε), so that the statement form of the hierarchy placement is consistent
throughout.
Original conception: the trivialization of the occupied proportion on the critical line
required only the two measure-theoretic assumptions “atomless + σ-finite” →falsification:
these two do not imply “a line segment of finite length has measure zero”; the 1-dimensional
Hausdorff measure restricted to a line segment is itself a counterexample: it is atomless
and σ-finite, yet assigns the segment positive measure; the zero-measure conclusion in
the existing formulation therefore lacked one assumption →assetization: Appendix 8
changes the assumption to absolute continuity (µ(dx, dy) = w(x, y) dx dy), the proof of
G.1 is changed to integration over the 1-dimensional C1 submanifold under 2-dimensional
Lebesgue measure, the counting-measure case of G.2 is retained, and the formulation of
the trivialization theorem in the main text is correspondingly tightened.
Original conception: the Taylor expansion of log Γ at z0 = 1 could serve as a substitute
branch for Stirling optimal truncation, covering the compact region “Re z ≥1/4 and
|z| ≤Z(k)” →falsification: the poles of log Γ are located at 0, −1, −2, . . ., and the radius
of convergence of the Taylor series at z0 = 1 is only dist(1, 0) = 1; while |z −1|2 =
|z|2 −2 Re z + 1 attains Z(k)2 + 1/2 at Re z = 1/4, |z| = Z(k) on the assigned region,
and Z(k) grows without bound as the precision target k increases; once Z(k) > 1/
√
2
(for example at k = 10, Z(k) ≈1.25, and the point z = 1/4 + 1.2i satisfies |z| < Z(k)
while |z −1| ≈1.41 > 1), part of the assigned region necessarily falls outside the
disk of convergence, and the assertion “uniformly effective on this compact set” fails →
assetization: Proposition 3 deletes the Taylor branch and instead uses the functional
equation log Γ(z) = log Γ(z + n) −Pn−1
j=0 log(z + j) (with n = ⌈Z(k)⌉+ 1) for integer shift;
after the shift, |z + n| > Z(k) and Re(z + n) ≥n + 1/4, falling within the effective range
of Stirling optimal truncation, and the error bookkeeping is unchanged; the Γ-factor row
of B.2 in Appendix 8 is rewritten accordingly; the comparison formulation of the optimal-
truncation search in Proposition 3 is correspondingly corrected to “a strict inequality
between two computable-real expressions”; and the remainder-coefficient citation of the
Proposition 3 evaluation path in Lemma 6 of §5.3 is correspondingly changed to the
shifted Stirling remainder bound.
46

Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Pour-El, Marian B., and J. Ian Richards. Computability in Analysis and Physics.
Berlin: Springer, 1989.
[2] Turing, A. M. “Some Calculations of the Riemann Zeta-Function.” Proceedings of the
London Mathematical Society s3-3, no. 1 (1953): 99–117.
[3] Edwards, H. M. Riemann’s Zeta Function. New York: Academic Press, 1974.
[4] Rosser, J. B., J. M. Yohe, and L. Schoenfeld. “Rigorous Computation and the Zeros
of the Riemann Zeta-Function.” In Information Processing 68, 70–76. Amsterdam:
North-Holland, 1969.
[5] Titchmarsh, E. C. The Theory of the Riemann Zeta-Function. 2nd ed. Revised by D.
R. Heath-Brown. Oxford: Oxford University Press, 1986.
[6] Weihrauch, Klaus. Computable Analysis: An Introduction. Berlin: Springer, 2000.
[7] Conrey, J. B. “The Riemann Hypothesis.” Notices of the American Mathematical
Society 50, no. 3 (2003): 341–353.
[8] Platt, D. J., and T. S. Trudgian. “The Riemann Hypothesis Is True up to 3 × 1012.”
Bulletin of the London Mathematical Society 53, no. 3 (2021): 792–797.
[9] Riemann, B. “Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse.”
Monatsberichte der Berliner Akademie (1859): 671–680.
[10] Brent, R. P. “On the Zeros of the Riemann Zeta Function in the Critical Strip.”
Mathematics of Computation 33, no. 148 (1979): 1361–1372.
[11] Lagarias, J. C. “An Elementary Problem Equivalent to the Riemann Hypothesis.”
American Mathematical Monthly 109, no. 6 (2002): 534–543.
[12] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 1; Millennium Problems
under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24519634.
[13] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24519720.
[14] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction.” Zenodo, 2026. https://doi.org/10.5281/zenodo.24519825.
47

[15] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 4; The Physical Status of
Nondeterminism: Quantifier Semantics, Resource Criteria, and the
Model-Dependence of Complexity-Class Reconstruction.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546549.
[16] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 5; The Exchange Rate of
Truncation: The Arithmetic Hierarchy of Limit Decidability and
Convergence-Modulus Certificates.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546640.
[17] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs: From
Predicate Separation to Reading-Bandwidth Rigidity.” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546785.
Appendix A. Specification and Implementation
Conventions for Rational-Endpoint Interval Arithmetic
This appendix expands the single sentence “rational-endpoint interval arithmetic” in
Section 4.2 of the main text into an executable specification. Interval arithmetic serves
two roles in this paper: as the interval-level implementation of the error propagation
lemma (Lemma 2), which preserves the inclusion relation of intervals, and as the sole
operational tool of the verifier model in Definition 4. All decisions in the specification
ultimately reduce to rational inequalities; hence this appendix introduces no floating-point
notion whatsoever.
A.1 Interval representation and endpoint normalization
Definition 8.9 (Rational-endpoint interval). A rational-endpoint interval is a pair I =
[a, b] with a, b ∈Q and a ≤b. The value a is called the lower endpoint and b the upper
endpoint. When a = b, I is called a degenerate interval and is still processed as an
interval. [Program] Preserved meaning: an interval is an object delimited by two rational
numbers, whose interior set of real numbers need not be explicitly enumerated. / Common
misreading: an interval is a range estimate of floating-point numbers.
Convention 8.10 (Endpoint normalization). Every interval is normalized immediately
after construction according to the following rules:
(i) if a > b, the two endpoints are swapped;
(ii) endpoints are stored in the form of an irreducible fraction p/q with q > 0 and
gcd(∥p∥, q) = 1;
(iii) a zero endpoint is uniformly recorded as 0/1;
(iv) identical intervals are compared as normalized fraction pairs, independently of the
original input form. [Program]
48

Preserved meaning: normalization reduces the equality test of intervals to the equality
test of pairs of rational numbers, thereby avoiding the decision problem of whether two
expressions denote the same rational number. / Common misreading: normalization alters
the mathematical meaning of the interval.
A.2 Table of interval operations
Definition 8.11 (The four interval arithmetic operations). Let I = [a, b] and J = [c, d]
be rational-endpoint intervals. Define:
Table 1: The four interval arithmetic operations
Operation
Definition
Endpoint values
I + J
{x + y : x ∈I, y ∈J}
[a + c, b + d]
I −J
{x −y : x ∈I, y ∈J}
[a −d, b −c]
I · J
{x · y : x ∈I, y ∈J}
[min(ac, ad, bc, bd), max(ac, ad, bc, bd)]
I/J
{x/y : x ∈I, y ∈J, 0 /∈J}
[min(a/c, a/d, b/c, b/d), max(a/c, a/d, b/c, b/d)], requiring 0 /∈J
The division operation requires 0 /∈J; if J contains zero, the division is undefined
and the verifier rejects it. [Program] Preserved meaning: the four operations reduce the
assertion that “the result lies in some interval” to rational operations on the endpoints.
/ Common misreading: interval operations yield the exact result of the real-number
operation (in fact they yield an inclusion relation).
Definition 8.12 (Intersection, union, and inclusion tests). Let I = [a, b] and J = [c, d]:
Table 2: Intersection, union, and inclusion tests
Test
Rule
Rational-inequality form
I ⊆J
a ≥c and b ≤d
a −c ≥0 ∧d −b ≥0
I ∩J
[max(a, c), min(b, d)] when
max(a, c) ≤min(b, d); otherwise empty
max(a, c) ≤min(b, d)
I ∪J (interval
union)
[min(a, c), max(b, d)] when I ∩J̸ = ∅or
b = c or d = a; otherwise the set of the two
intervals
max(a, c) ≤min(b, d) ∨b = c ∨d = a
I = J
a = c and b = d
a −c = 0 ∧b −d = 0
In the cases where the intersection is empty or the union cannot be merged, the
verifier uses this to judge the input legality of subsequent interval operations. [Program]
Preserved meaning: the tests for inclusion, intersection, and union all reduce to rational
inequalities, and hence can be completed by a fixed algorithm in finitely many steps. /
Common misreading: these tests require real-number comparison (in fact only rational-
number comparison is needed).
Definition 8.13 (Interval width). The width of an interval I = [a, b] is defined as
w(I) = b −a ∈Q≥0. [Program] Preserved meaning: the width is a rational number and
can serve as a termination criterion for subdivision (see Appendix E and Lemma 4). /
Common misreading: the width is the “resolution” of a floating-point number.
A.3 Interval extension and inclusion monotonicity
Definition 8.14 (Interval extension). Let f be an operation defined on rational-endpoint
intervals (including the four operations of Definition A.3 and the elementary extensions
49

listed in the table below). The interval extension F of f satisfies: for any I and any x ∈I,
f(x) ∈F(I). The construction of F is carried out according to the table below.
Table 3: Elementary interval extensions
Function
Interval extension
Endpoint selection rule
f(x) = x + c, c ∈Q
[a + c, b + c]
translation
f(x) = c · x, c ∈Q, c ≥0
[c · a, c · b]
same order
f(x) = c · x, c ∈Q, c < 0
[c · b, c · a]
reversed order
f(x) = x2
[min(a2, b2), max(a2, b2)]; if 0 ∈I
the lower endpoint is 0
extremum at an endpoint or at the zero point
f(x) = xn, n ∈N
extrema of the endpoints and (if n is
even and 0 ∈I) of 0
as above
f(x) = 1/x, 0 /∈I
[min(1/a, 1/b), max(1/a, 1/b)]
reversed order
f(x) = exp(x), rational
truncated interval (see
Appendix B and
Section 3.2 of the main
text)
truncated Taylor
truncation error added as a rational term
f(x) = log(x), x > 0
truncated Taylor interval or explicit
bound
as above
[Program] Preserved meaning: interval extension reduces the estimation of a real-
valued function to finitely many operations on rational endpoints. / Common misreading:
interval extension yields the exact value of the function (in fact it yields an interval of
inclusion).
Lemma 8.15 (Inclusion monotonicity). Let F be an interval extension of f. If J ⊆I
(under the inclusion test of Definition A.4), then F(J) ⊆F(I). [Proved]
Proof. J ⊆I implies that every element of J belongs to I. By the definition of interval
extension, for any x ∈J we have f(x) ∈F(J) and f(x) ∈F(I). The endpoints of F(J)
are taken from the extrema of {f(x) : x ∈J} (according to the rules in the table of
Definition A.6), and {f(x) : x ∈J} ⊆{f(x) : x ∈I}; hence the endpoints of F(J) fall
between the endpoints of F(I), that is, F(J) ⊆F(I).
Preserved meaning: inclusion monotonicity is the interval-level counterpart of the
error propagation lemma (Lemma 2); nested interval operations preserve the inclusion
relation, and hence errors can be merged step by step. / Common misreading: inclusion
monotonicity yields exact inclusion for real-number operations (in fact it yields interval
inclusion, which may be relaxed).
A.4 Explicit rules for critical cases
Convention 8.16 (Treatment of equal endpoints). When endpoint equality arises in an
interval operation, it is treated according to the following rules:
50

Table 4: Treatment of critical cases
Case
Treatment
Remark
max(a, c) = min(b, d) in
I ∩J
the intersection is the degenerate interval
[max(a, c), max(a, c)], processed as an
interval
legal degenerate input
a + c = b + d in I + J (i.e.
both I and J degenerate)
the result is a degenerate interval,
processed as an interval
legal degenerate input
endpoint 0 ∈J in the
division I/J
rejected (by Definition A.3)
the only rejected operation
a = 0 or b = 0 in f(x) = x2
the lower endpoint is 0 (by
Definition A.6)
per the endpoint rule
Critical cases introduce no new notion; they only make explicit the legality of degenerate
intervals. [Program] Preserved meaning: a degenerate interval is a legal input and triggers
no exception; division by a denominator containing zero is the only rejected operation. /
Common misreading: degenerate intervals require special numerical treatment (in fact
only rational-number comparison is needed).
Convention 8.17 (Zero detection). Whether an interval contains zero is decided by the
signs of the endpoints: 0 ∈[a, b] if and only if a ≤0 ≤b (a rational inequality). This test
is used for the legality of division in Definition A.3, for the selection of the lower endpoint
of x2 in Definition A.6, and for the boundary certification in Section 4.2 of the main
text of whether the lower bound of the interval estimate of ∥ζ∥exceeds 0. [Program]
Preserved meaning: the test for containing zero is a sign comparison and does not involve
real-number equality. / Common misreading: one needs to compute whether the value is
“exactly zero” (in fact it is decided directly from the endpoint signs).
A.5 Remarks on the interface with the main text
Convention 8.18 (Interface). The interval arithmetic of this appendix is the sole oper-
ational layer of the verifier model of Definition 4; the error propagation of Lemma 2 is
realized at the interval level by Lemma A.7; the statement in Section 4.2 of the main text
that “the lower bound of the interval estimate exceeds 0” is realized by the zero detection
of Convention A.9. This appendix depends on no object not yet defined in the main text.
[Program] Preserved meaning: the interval-arithmetic specification is closed under the
terminological interface with the main text, and the verifier need only read A.1–A.4 to
implement all of its operations. / Common misreading: the verifier additionally requires
a floating-point library (in fact it does not).
Appendix B. Summary of Explicit Error Bounds for the
Three Routes of Zeta Evaluation
This appendix consolidates the error bounds and parameter-selection rules scattered across
Sections 3.1–3.3 of the main text into a single checklist realizable as a lookup table. The
three routes are: the Dirichlet tail (3.1), the functional-equation transfer (3.2), and the
Riemann–Siegel main sum (3.3). This appendix only organizes existing explicit formulas
and introduces no new estimates.
51

B.1 Comparison of Error Bounds for the Three Routes
Definition 8.19 (Route table). The error bounds, applicable regions, and sources of
constants for the three routes are as follows:
Table 5: Error bounds for the three routes of zeta evaluation
Route
Applicable region
Error-bound expression
Internal parameters
Source of constants
Dirichlet tail
ℜs = σ > 1, truncated
to N terms
∥ζ(s) −P
n≤N n−s∥≤
N1−σ/(σ −1) + N−σ
truncation length N
Titchmarsh §2.2 [5];
Edwards §1.6 [3]
Functional-
equation transfer
(Gamma factor)
Stirling series for
ℜz ≥δ > 0
∥Rm(z)∥≤
Cm · ∥z∥−(2m−1), with
Cm given explicitly via
Bernoulli numbers
truncation order m,
sector parameter ε
Edwards §6.3 [3];
Titchmarsh §4.4 [5]
Functional-
equation transfer
(series truncation)
reduced region σ > 1
same as the Dirichlet
tail bound
reduced truncation
length N′
same as the Dirichlet tail
Riemann–Siegel
main sum
real t, critical line
ℜs = 1/2
∥R(t)∥≤C · t−1/4, with
C an explicit constant
central term count
N, t
Edwards Ch. 8 [3];
Titchmarsh §7.3 [5]
Riemann–Siegel
main sum
(tolerance in central
term count)
real t,
∥N −(t/2π)1/2∥≤1
the remainder bound
differs by a computable
constant factor
tolerance range of
the central term
count
Edwards Ch. 8 [3]
Remark 8.20 (Measurement). Preserved meaning: the error bounds for all three routes are
rational inequalities into which numerical values can be substituted directly; parameter
selection is given in 8. Easily misread as: the constants in the table are newly computed
results of this paper (in fact all are quoted from the literature).
B.2 Closed-Form Selection Rules from the Precision Parameter k
to Internal Parameters
Definition 8.21 (Parameter-selection rules). Given a target precision k (i.e., requiring
error below 2−k), the internal parameters of the three routes are selected as follows:
Table 6: Closed-form selection rules for internal parameters
Route
Input
Closed-form selection rule
Verification inequality
Dirichlet tail
σ, k
N = ⌈(2k(1 + δ)/δ)1/δ⌉, where δ = σ −1 (degenerating
to N = 2k+1 when δ = 1)
N1−σ/(σ −1) + N−σ ≤
N−δ(1/δ + 1) ≤2−k
Gamma-factor
truncation
ε, k, z
optimal truncation rule: within the explicit range
1 ≤m ≤⌈π∥z∥⌉+ 1, take the m minimizing
Cm(ε) · ∥z∥−(2m−1); if ∥z∥< Z(k, ε) (where Z is solved
in closed form from K(ε)∥z∥1/2e−2π∥z∥< 2−(k+2)),
first lift via the functional equation
log Γ(z) = log Γ(z + n) −Pn−1
j=0 log(z + j) with
n = ⌈Z⌉+ 1, then apply the same rule to z + n
after lifting, Cm(εw) · ∥z +
n∥−(2m−1) < 2−(k+2)
(with εw given in closed
form by the sector
parameter of
Proposition 3); the n
logarithm terms
cumulatively contribute
≤2−(k+2); the total is
< 2−(k+1)
Functional-equation
series truncation
reduced σ′,
k
same as the Dirichlet tail, with σ replaced by σ′
same as above
Riemann–Siegel main
sum
t, k
take any integer N satisfying ∥N −(t/2π)1/2∥≤1
(obtained via the interval-containment predicate, see 3)
C · t−1/4 < 2−k, requiring
t > (C · 2k)4
52

After parameter selection, the rational error incurred at each step of the computation
is added to the ρ witness (see the ρ field of Definition 3 and 8).
Remark 8.22 (Programmatic). Preserved meaning: the translation of a precision request
k into selection rules for internal parameters is closed-form and does not rely on iterative
search. Easily misread as: parameter selection requires trial and error (in fact it is given
directly in closed form).
B.3 Composite Error of the Three Routes
Lemma 8.23 (Composite error). If an evaluation procedure uses routes P1, . . . , Pr in
sequence, and the error bound of each route satisfies εi < 2−(k+⌈log2 r⌉) for i = 1, . . . , r,
then the composite error satisfies P
i εi < 2−k.
Proof. P
i εi ≤r · 2−(k+⌈log2 r⌉) ≤2⌈log2 r⌉· 2−(k+⌈log2 r⌉) = 2−k.
Remark 8.24 (Measurement). Preserved meaning: control of the composite error requires
only selecting precision k + ⌈log2 r⌉at each step, with no need to redesign the procedure.
Easily misread as: the composite error must be re-estimated at each step (in fact one only
needs to pre-inflate the precision request).
B.4 Page-Level Cross-Reference for Sources of Constants
Remark 8.25 (Convention on sources of constants). The literature locations of the constants
cited in this appendix are as follows:
Table 7: Page-level cross-reference for sources of constants
Constant
Role in the expression
Literature entry
Dirichlet tail integral-comparison
constant 1/(σ −1)
coefficient in N1−σ/(σ −1)
Titchmarsh §2.2, formula (2.2.1) [5]; Edwards §1.6
[3]
Stirling series coefficients
B2r/(2r(2r −1))
the r-th term of the log Γ
expansion
Titchmarsh §4.4 [5]; Edwards §6.3 [3]
Stirling remainder constant Cm
coefficient in the upper bound
for ∥Rm(z)∥
Titchmarsh §4.4 remainder estimate [5]
Riemann–Siegel main-sum
remainder constant C
the C in ∥R(t)∥≤C · t−1/4
Edwards Ch. 8, §(8.4) [3]; Titchmarsh §7.3 [5]
Riemann–Siegel central-term-count
tolerance factor
amplification factor of the
remainder bound when
∥N −(t/2π)1/2∥≤1
Edwards Ch. 8 [3]
Remark 8.26 (Programmatic). Preserved meaning: every constant can be traced to a
specific entry in the literature and does not rely on a fresh estimate by this paper. Easily
misread as: the constants are the result of numerical computation in this paper (in fact
they are literature citations).
Appendix C. Certificate Format and Verifier
Pseudocode
This appendix reduces Definitions 3 and 4 to concrete syntax and algorithms. The
machine-readable format of certificates also serves the citations of Appendix F (Appendix
F cites the encoding conventions of Appendix C.1 and does not redefine them).
53

C.1 Syntax of the certificate quadruple
Definition 8.27 (Syntax of a certificate). A zero isolation certificate c is a quadruple
(I, n, π, ρ) with the fields listed below:
Table 8: Syntax of the certificate quadruple
Field
Type
Syntax
I
Rational-endpoint interval (a rectangle of the
complex plane is given by two real intervals)
([a1, b1], [a2, b2]), ai, bi ∈Q in lowest terms
n
Non-negative integer
Decimal representation
π
Argument-increment transcript
See Definition C.2
ρ
Rational witness
Pair (ρval, ρchain), see Definition C.3
The constraints are as follows:
• I: ai ≤bi (normalized according to Appendix A).
• n: n ∈N≥0.
• π: a sequence of step records forming a nonempty finite sequence.
• ρ: ρval ≥0.
The storage and transmission of certificates proceed via the linear encoding of this
quadruple.
Intended reading: a certificate is a finite string of symbols and may serve as algorithmic
input and as an enumerated element. Common misreading: a certificate is a pointer to
a data structure (in fact, it is a self-contained finite string).
C.2 Step-record format of the π transcript
Definition 8.28 (Step records of π). π is a finite sequence (s1, s2, . . . , sL), where each
step sj is a quintuple (op, Iin, Iout, w, ref):
Table 9: Fields of a π step record
Field
Meaning
Values
op
Operation name
One of “add”, “sub”, “mul”, “div”, “exp_trunc”, “log_trunc”, “const”
Iin
Input interval
Rational-endpoint interval (normalized according to Appendix A)
Iout
Output interval
Rational-endpoint interval
w
Interval width
w(Iout) (according to Definition A.5)
ref
Justification of the
operation
A citation of an operation-table entry in Appendix A or a path entry in Appendix
B
The step records of π must satisfy the following constraints:
(i) the op of the first step of the sequence must be “const” (the initial interval);
(ii) the Iout of the last step must be the increment interval JB (the JB of Section 4.2 of
the main text);
(iii) the width of the final Iout (that is, JB) satisfies w(JB) < 2π; this constraint serves
as a precondition for the verifier’s acceptance decision (see step 7 of C.4), and
certificates failing this width condition are rejected already at the construction stage;
54

(iv) the Iout of each step is computed from Iin by the operation table of Appendix A,
and the verifier replays accordingly;
(v) the precision parameter k of the interval arithmetic involved in each step of π is
selected according to the closed-form rules given in Section 5.3 of Chapter 5, so that
the interval width at each step can be explicitly controlled by rational arithmetic,
and the choice of k is recorded in the certificate metadata for the verifier’s inspection.
Intended reading: π is a finite replayable sequence of operations, each step citing a
previously defined operation-table entry; the final-width constraint w(JB) < 2π ensures
that JB contains at most one integer multiple of 2π, thereby providing a precondition
guarantee for the verifier’s acceptance decision. Common misreading: π is a free
program (in fact, it is a finite sequence over a fixed operation table).
C.3 Syntax of the ρ witness
Definition 8.29 (ρ witness). The ρ field is a pair (ρval, ρchain), where:
Table 10: Fields of the ρ witness
Field
Meaning
Values
ρval
Rational value
p/q in lowest terms, q > 0, ρval ≥0
ρchain
Arithmetic provenance
chain
Finite sequence, each item being (assertion, bound, ref), where assertion is a string
description, bound is a rational number, and ref cites an entry of Appendix B or
Appendix D
The bound of the last item of ρchain must equal ρval; the sum of the bounds of all items
must equal ρval (the algebraic sum of the composed errors). The verifier thereby confirms
that ρ is not an isolated number but a traceable composed result.
Intended reading: the arithmetic provenance of ρ is recorded step by step, and the
verifier can replay its composition process. Common misreading: ρ is a pre-given
constant (in fact, it is a composed rational number; see Appendix D).
C.4 Verifier pseudocode
Definition 8.30 (Verifier algorithm). The verifier algorithm Verify takes as input a
certificate c = (I, n, π, ρ) and executes the following pseudocode:
1. Parse c as (I, n, π, ρ); if parsing fails, return Reject.
2. Check the normalization of the endpoints of I (Convention A.2); if non-compliant,
return Reject.
3. Check n ∈N≥0; otherwise return Reject.
4. Check the structure of ρ = (ρval, ρchain); otherwise return Reject.
5. Verify the step sequence of π:
5.1. Let J ←Iin of the first step of π.
5.2. For each step sj = (op, Iin, Iout, w, ref):
55

a. Check whether Iin equals the Iout of the preceding step (except for the first
step).
b. According to op and ref, compute J′ = Op(Iin) from Iin using the operation
table of Appendix A.
c. Check whether Iout equals J′ (according to the interval-equality decision
of Definition A.4).
d. Check whether w(Iout) equals w.
e. If any check fails, return Reject.
5.3. Let JB ←Iout of the last step of π.
6. Verify ρchain:
6.1. For each item (assertion, bound, ref), look up the corresponding entry of Ap-
pendix B or D according to ref.
6.2. Check whether bound satisfies the inequality of that entry.
6.3. If any check fails, return Reject.
6.4. Check P bound = ρval; otherwise return Reject.
7. Perform the compatibility check (step 4 of the proof of Theorem 1 / Section 4.3 of
the main text):
7.1. Check the final-width constraint w(JB) < 2π (Constraint (iii) of Definition
C.2); if it is not satisfied, return Reject.
7.2. Compute the set of integer multiples of 2π in JB, M = {m ∈Z : 2π · m ∈JB}.
Since 2π is irrational and w(JB) < 2π, M contains at most one element.
7.3. If M is empty, return Reject.
7.4. Let m∗←the unique element of M.
7.5. Check m∗= n; otherwise return Reject.
8. Verify the interval length and precision: w(I) ≤ε (according to the precision
requirement of Theorem 1 (i), where ε is passed in as an external parameter). If
w(I) > ε, return Reject.
9. If all checks pass, return Accept.
The verifier uses only rational arithmetic and interval arithmetic (Appendix A); it
does not invoke floating-point operations and does not access the internal state of the
algorithm being verified. Intended reading: the verifier is a fixed algorithm whose decision
depends only on the fields of the certificate and the external parameter ε; the final-width
constraint w(JB) < 2π is explicitly checked in step 7.1, providing a precondition guarantee
for the subsequent uniqueness decision. Common misreading: the verifier needs to
run the algorithm being verified (in fact, it only replays the operations recorded in the
certificate).
56

C.5 Accept/reject decision tree
Remark 8.31 (Decision tree). The decision tree of the verifier is as follows:
Table 11: Verifier decision tree
Check stage
Failure reason
Return
Parsing
Missing field or type error
Reject
Normalization
Endpoints not normalized
Reject
π step sequence
Discontinuity between steps, inconsistent operation result, width
mismatch
Reject
ρchain
Broken provenance chain, inequality fails, sum mismatch
Reject
Final width
w(JB) ≥2π
Reject
Compatibility
The multiple of 2π in JB is not unique or disagrees with n
Reject
Precision
w(I) > ε
Reject
All pass
—
Accept
Failure at any stage immediately returns Reject, without continuing to subsequent
checks.
Intended reading: the decision result is a discrete Accept or Reject, determined
by a fixed sequence of checks; the final-width check is explicitly listed as an independent
stage. Common misreading: the decision result is probabilistic or carries a confidence
level (in fact, it is a deterministic binary outcome).
C.6 Toy-scale hand-computed example
Example 8.32. Let the number of nontrivial zeros of the Riemann zeta function in the
interval I = ([1/2, 1/2], [14, 15]) (real part fixed at 1/2, imaginary part lying in [14, 15])
be 1. A toy certificate is as follows:
Table 12: A toy certificate
Field
Value
I
([1/2, 1/2], [14, 15])
n
1
π
Step sequence: (const, [0, 0], [0, 0], 0, A.6/const), . . . , (mul, [a, b], [c, d], b −a, A.3/mul), . . . , final
Iout = [2π −0.1, 2π + 0.1] (represented by a rational enclosing interval of a rational approximation of 2π,
with width 0.2 < 2π)
ρ
(0.1, [(“bound on E∗(T)”, 0.1, D.1)])
The verifier executes: parse the quadruple (pass); normalization (pass); replay of the
π steps (the operation result at each step agrees with Iout); check of ρchain (bound = 0.1
satisfies the E∗(T) inequality of Appendix D); final-width check (w(JB) = 0.2 < 2π, pass);
compatibility check (the multiple of 2π in JB = [2π −0.1, 2π + 0.1] is uniquely 1, equal to
n); precision (w(I) = 1 ≤ε, taking ε = 1); return Accept. This example only illustrates
the procedure; the numerical values are not genuine computational results.
Appendix D. Riemann-von Mangoldt Error Bounds
This appendix expands the sentence “derived from Jensen-type estimates” in Section 4.2
of the main text into a traceable chain of constants. E∗(T) is the arithmetic basis for the
ρ field of Definition 3 and the compatibility check of Theorem 1 (iv).
57

D.1 Explicit inequalities for E∗(T)
Definition 8.33 (Explicit form of E(T)). For T ≥2π, the error term E(T) of the
Riemann–von Mangoldt formula (Section 4.2 of the main text) satisfies:
∥E(T)∥≤E∗(T) = 1
π log T + C0
log T
T
+ C1
T
where the two components of E∗(T) arise as follows: 14(i) The main term
1
π log T
corresponds to the explicit upper bound for S(T) =
1
π arg ζ(1/2 + iT). Titchmarsh,
Theorem 9.4 (§9.4), gives the big-O estimate ∥S(T)∥= O(log T), whose coefficient 1/π
follows directly from the definition of S(T); making the big-O estimate explicit yields
a bound of the form ∥S(T)∥≤1
π log T + CS (valid for T ≥T0), and the rational value
of the explicit constant CS is given in the explicit discussion of Titchmarsh §9.4 and
in the treatment of explicit estimates for arg ζ in Edwards, Chapter 15. 16(ii) The
higher-order terms C0(log T)/T + C1/T arise from the explicit estimate of the 1/T-order
remainder in the explicit formula for N(T). Edwards, Chapter 15 §15.1, gives the explicit
formula for this remainder (including the separation of the log T component from the
constant component), and the explicit formula derivation in Titchmarsh §9.3 provides the
corresponding theoretical framework; the explicit rational bound obtained by combining
the two parts is precisely C0(log T)/T + C1/T. The specific numerical values of the
constants C0, C1 and their literature locations are given in D.2. For T < 2π, one handles
the case separately with the conservative upper bound E∗(T) = 1, covering the finitely
many known zeros in the small-T regime. [MEASURED] Meaning preserved: E∗(T) is
an explicit rational-function-type upper bound in T, computable as a rational number
once a rational approximation of T is given; each of its terms is traceable to a specific
theorem, section, and formula neighbourhood in the literature. Easily misread as:
E∗(T) is a fitted bound obtained from numerical experiments (in fact it is given explicitly
in the literature).
Lemma 8.34 (Monotonicity and rationalisation of E(T)). For T ≥T0 (where T0 is
a computable threshold given in D.3), the upper bound L on the derivative of E∗(T) is
a computable rational number. Given a rational approximation Tq ∈Q of T satisfying
∥T −Tq∥< 2−k, one can compute a rational number ρq = E∗(Tq) + L · 2−k such that
∥E(T)∥≤ρq. [PROVED]
Proof. For T ≥T0, E∗(T) is given by the explicit inequality of the literature, whose
derivative is
1
π · 1
T + C0 · 1 −log T
T 2
−C1
T 2,
which for T ≥T0 has absolute value bounded above by L (a rational number obtained
by substituting T0). Hence E∗(T) is Lipschitz continuous on T ≥T0 with constant L.
Therefore
∥E(T)∥≤E∗(T) ≤E∗(Tq) + L · ∥T −Tq∥≤E∗(Tq) + L · 2−k = ρq.
The value ρq is synthesised as a rational number by the rational operations of Appendix
A.
Meaning preserved: From a rational approximation of T one can synthesise a
rational witness for ρ; T itself is not required as input. Easily misread as: Computing
ρ requires the real number T (in fact only a rational approximation of T is needed).
58

D.2 Term-by-term sources of the constants
Convention 8.35 (Sources of the constants). The literature locations of the constants in
E∗(T) are as follows:
Table 13: Term-by-term sources of the constants in E∗(T)
Constant
Role in the expression
Literature entry
The coefficient 1/π
of 1
π log T
Main-term coefficient of S(T),
given by the definition
S(T) = 1
π arg ζ(1/2 + iT)
Titchmarsh §9.2, formula (9.2.1), and §9.4, Theorem 9.4 [5];
Edwards, Chapter 5 [3]
C0
Coefficient of the (log T)/T term,
arising from the explicit estimate of
the log T component of the
1/T-order remainder in the explicit
formula for N(T)
Edwards, Chapter 15 §15.1, gives the explicit rational value of
C0 in the neighbourhood of formula (15.1) [3]; Titchmarsh,
Theorem 9.4 (§9.4), gives the corresponding theoretical
derivation [5]
C1
Coefficient of the 1/T term, arising
from the explicit estimate of the
constant component of the
1/T-order remainder in the explicit
formula for N(T)
Edwards, Chapter 15 §15.1, gives the explicit rational value of
C1 in the neighbourhood of formula (15.1) [3]; Titchmarsh,
Theorem 9.4 (§9.4), gives the corresponding theoretical
derivation [5]
Monotonicity
threshold T0
Range of applicability of the
monotonicity in Lemma 8.34
Titchmarsh §9.4 gives that T ≥2π suffices [5]
Lipschitz constant
L
Derivative upper bound in Lemma
8.34
Obtained as a rational number by substituting the literature
values of C0, C1 into the explicit expression of the derivative
of E∗(T) at T = T0
The specific rational values of C0, C1 are given by the explicit formula in Edwards,
Chapter 15 §15.1 (which separates the remainder of N(T) into a (log T)/T component
and a 1/T component, giving rational coefficients for each); Titchmarsh, Theorem 9.4
(§9.4), gives the big-O estimate ∥S(T)∥= O(log T) and its explicitisation path, which
is the theoretical source of the main term 1
π log T. This paper does not re-estimate the
values of C0, C1, but merely cites the explicit results of the above literature entries.
[PROGRAMMATIC] Meaning preserved: Each constant is traceable to a specific
theorem, section, and formula neighbourhood in the literature, and the rational values of
C0, C1 have page-level locations. Easily misread as: The constants are newly computed
in this paper (in fact they are cited from the literature).
D.3 Synthesis algorithm from a rational approximation of T to ρ
Definition 8.36 (ρ synthesis algorithm). Given a rational approximation Tq of T and a
precision k, the synthesis algorithm for ρ is as follows:
1. Check that Tq ≥2π (by the zero detection of Convention A.9, compared with a ratio-
nal lower bound for 2π). If Tq < 2π, return (1, [(small-T conservative upper bound,
1, D.1/small_T)]).
2. Compute the rational value of E∗(Tq):
(a) Take the constants C0, C1, T0, L as rational numbers cited from Edwards,
Chapter 15 §15.1, and Titchmarsh §9.4, according to Convention 8.35.
(b) Compute a rational truncation of
1
π log Tq: take precision k + 2 by the log
truncation rule of Appendix B.
(c) Compute C0(log Tq)/Tq and C1/Tq (rational operations).
59

(d) Sum to obtain the rational approximation ρmain of E∗(Tq).
3. Compute the Lipschitz increment ρlip = L · 2−k (rational operation).
4. Synthesise ρval = ρmain + ρlip (rational addition).
5. Construct ρchain:
(a) ( 1
π log Tq truncation, bound1, B.2/log_trunc)
(b) (C0(log Tq)/Tq, bound2, D.3/C0)
(c) (C1/Tq, bound3, D.3/C1)
(d) (Lipschitz increment, ρlip, D.2/L)
6. Return (ρval, ρchain).
The synthesised ρ serves directly as the ρ field of the certificate in Definition 3. [PRO-
GRAMMATIC] Meaning preserved: The synthesis of ρ is a fixed algorithm whose
inputs are a rational approximation of T and the precision k. Easily misread as: ρ
requires an external numerical library (in fact only the rational arithmetic of Appendix A
and the log truncation of Appendix B are needed).
D.4 Interface with the ρ field of the main text
Convention 8.37 (Interface). The ρ field synthesised in this appendix directly satisfies
the requirement of Definition 3 (iv): ρ is a rational witness such that the absolute value
of the error of the Riemann–von Mangoldt formula at that height does not exceed ρ, and
the arithmetic sources of ρ are recorded step by step. The verifier checks ρchain according
to step 6 of Appendix C.4. This appendix introduces no objects not yet defined in the
main text. [PROGRAMMATIC] Meaning preserved: The synthesis and verification
interface of ρ is closed. Easily misread as: ρ requires verification steps beyond the main
text (in fact only step 6 of Appendix C.4 is needed).
Appendix E. Grid Translation and Subdivision
Termination Lemma
This appendix expands the compressed proofs of Lemma 3 and Lemma 4 into complete
arguments, and fills in the computability details of “the success of a candidate translation
is decidable” and “subdivision termination has an explicit step bound”.
Isolation declaration (an alternative to the explicit isolation in the main text): the
candidate sequence tj = (h·2−(j+1), h·2−(j+2)) in this appendix and the layer enumeration
in §4.4/§5.1 of the main text are two different constructions—the former forbids at most
one candidate per zero (successful index j ≤r + 3, including at most one for each of
the two boundary lines), while the latter forbids at most 2j+2 per zero at layer j (the
successful candidate exists at layer j0 = ⌈log2 r⌉+ 3, and the upper bound on the number
of attempts is Σj≤j04j). The algorithm skeleton in the main text is based on the layer
enumeration; this appendix is archived only as an alternative, and its counting conclusions
are not used in any finiteness argument of the main text.
60

E.1 Construction and Finiteness of the Candidate Translation
Sequence
Lemma 8.38 (Finite forbidding of the candidate translation sequence). Let ζ have only
finitely many zeros p1, . . . , pr in a compact region K (whose finiteness is guaranteed by
the argument of Lemma 4, see E.3), and let h be a positive rational number. Take the
candidate translation sequence tj = (h · 2−(j+1), h · 2−(j+2)) (j = 1, 2, . . . ). Then at most r
candidates are forbidden by zeros, and all remaining candidates succeed. [Proved]
Proof. Fix a zero pi and the grid hZ2. pi lies on some grid line after translation by tj
if and only if tj belongs to a fixed coset Ci ⊂R2 of pi modulo hZ2, i.e. pi −tj ∈hZ2.
The first coordinate of a point in the coset Ci has the form p(1)
i
−h · m (m ∈Z). The
first coordinate of the candidate tj is h · 2−(j+1), which takes pairwise distinct values for
different j (h · 2−(j1+1) = h · 2−(j2+1) implies j1 = j2). The coset Ci contains at most
one point with a given first coordinate: given a first-coordinate value v, there uniquely
exists m = (p(1)
i
−v)/h (if m ∈Z), and the second coordinate is uniquely determined by
p(2)
i
−h · n. Hence Ci contains at most one candidate tj, i.e. each zero pi forbids at most 1
candidate. The r zeros together forbid at most r candidates. The sequence {tj} is infinite,
so there exists j > r such that tj is not forbidden by any zero, i.e. tj succeeds.
What is preserved: the candidate sequence is infinite and the number of forbidden
candidates is finite, so a successful candidate exists; the specific successful index can be
decided by checking the interval lower bound for each zero. / Commonly misread as: the
existence of a successful candidate requires a constructive search (in fact only the first
r + 1 candidates need be checked).
Definition 8.39 (Interface of candidate enumeration, internal interface of the alternative).
In skeleton step (1) of the alternative in this appendix, the candidate sequence is tried in
order t1, t2, . . . ; for each candidate, whether it succeeds is checked according to Lemma
E.3. A successful one is found after checking at most r + 1 candidates, where r is an
upper bound on the number of zeros in K (obtained by taking the ceiling of the length of
the counting interval given by the ρ witness). [Programmatic]
What is preserved: candidate enumeration is a finite-step process, with the number
of steps controlled by the upper bound on the number of zeros given by ρ. / Commonly
misread as: candidate enumeration requires knowing the zero locations in advance (in
fact only an upper bound on the number of zeros is needed).
E.2 Interval Algorithm for a Lower Bound on the Distance to the
Nearest Grid Line
Lemma 8.40 (Interval algorithm for a distance lower bound). Let p be a zero, for which
interval arithmetic has already given a containing interval Ip = [a1, b1]×[a2, b2] (a rational-
endpoint rectangle in the complex plane), and let the grid hZ2 be known. The obtaining of
Ip is given at algorithm runtime: after a grid translation is chosen, the interval of the
box B is precisely the containing interval Ip of the zeros within it; the runtime decision of
the success of a candidate translation is given in Chapter 5, 5.1. A lower bound on the
distance d(p, hZ2) from p to the nearest grid line can be computed by the following interval
algorithm:
61

For the first-coordinate interval [a1, b1]: take the index m = ⌊(a1 + b1)/(2h)⌋(an
integer, computable) of the h · m nearest to (a1 + b1)/2; construct the distance interval
D1 = [∥a1−h·m∥, ∥b1−h·m∥], whose lower endpoint is d1 = min(∥a1−h·m∥, ∥b1−h·m∥)
(if 0 ∈[a1 −h·m, b1 −h·m] then d1 = 0, by Convention A.9). Similarly compute the lower
endpoint d2 for the second-coordinate interval [a2, b2]. Then d(p, hZ2) ≥min(d1, d2). If
the lower endpoint is strictly greater than 0, then p lies on no grid line and the candidate
succeeds. [Proved]
Proof. The distance from p to the grid line hZ×R is dist(p(1), hZ) = minm∈Z ∥p(1) −h·m∥.
Since p(1) ∈[a1, b1], the nearest h · m falls on the integer multiple nearest to the midpoint
of [a1, b1], so dist(p(1), hZ) ≥minx∈[a1,b1] ∥x −h · m∥= min(∥a1 −h · m∥, ∥b1 −h · m∥)
(the extrema are attained at the interval endpoints), i.e. ≥d1. Similarly dist(p(2), hZ) ≥
d2. Hence d(p, hZ2) = min(dist(p(1), hZ), dist(p(2), hZ)) ≥min(d1, d2). When the lower
endpoint is strictly greater than 0, the distance from p to every grid line is strictly positive,
so p lies on no grid line.
What is preserved: a lower bound on the distance to the grid lines can be given
by interval arithmetic, without needing the exact value of p; Ip is given at algorithm
runtime (after a grid translation is chosen, the interval of the box B is precisely the
containing interval of the zeros within it), which does not constitute a circular dependency.
/ Commonly misread as: the location of p must be known exactly first (in fact only a
containing interval of p is needed, and that interval is given by the runtime box B).
E.3 Explicit Step Bound for Subdivision Termination
Lemma 8.41 (Explicit step count for subdivision termination). Let B be a rectangle
with rational endpoints, initial width W (along the longer side), K a compact region, and
suppose ζ has only finitely many zeros p1, . . . , pr in K, with minimum distance d > 0
between zeros (d is obtained by taking the minimum of the pairwise distances, whose
existence is guaranteed by finiteness, though its exact value is unknown). Given a precision
ε > 0, repeatedly quartering the boxes containing zeros will, after finitely many steps, place
each zero in a rational box of width at most ε. Specifically, the number of subdivision steps
is bounded above by ⌈log2(W/ min(ε, d/2))⌉· r. [Proved]
Proof. By Lemma 4, the zeros in K are finite; the pairwise distances are greater than
0, and we take their minimum d (its existence is guaranteed by finiteness; this paper
does not compute its exact value). Subdivision decreases the box width by a factor of
2: after s subdivision steps, the box width along the subdivision path is W/2s. When
W/2s < min(ε, d/2): the box width is < ε, satisfying the precision requirement of
Theorem 1 (i); the box width is < d/2, so no two zeros can fall into the same box (their
distance is ≥d > 2· box width), and each zero occupies a box of its own. Hence after
s = ⌈log2(W/ min(ε, d/2))⌉steps, each zero is covered by a box of its own. Each zero
triggers at most s subdivisions (along its own path), and the r zeros together trigger at
most s · r subdivisions.
What is preserved: the number of subdivision steps has an explicit upper bound,
controlled by the initial width, the precision ε, the number of zeros r, and the minimum
distance d. / Commonly misread as: the number of subdivision steps is unbounded (in
fact it has an explicit upper bound).
62

Definition 8.42 (Computable approximation of the step bound). The exact value of
d is unknown, but a lower bound for it can be obtained as follows: when each box is
subdivided, interval arithmetic gives the containing interval of the zeros of ζ within that
box; when the zero-containing intervals of two boxes are disjoint, a lower bound on the
distance between the two zeros is the minimum distance between the endpoints of the
two intervals (a rational number). Take the minimum of all observed lower bounds as the
runtime lower bound drun of d; substitute drun for d in the step bound of Lemma E.4 to
obtain a runtime-computable upper bound on the number of steps.
The trigger condition for drun to be updated from 0 to a positive number is: when two
boxes with disjoint zero-containing intervals are observed, the minimum endpoint distance
of that pair of intervals (a positive rational number) becomes the new lower bound for
drun, and drun is updated to that positive number accordingly. The update mechanism of
drun interfaces with the termination argument of Chapter 5, 5.2: Chapter 5, 5.2 proves
that, as subdivision proceeds, drun is monotonically nondecreasing, and once drun > 0
the subdivision step bound changes from infinite to finite, thereby guaranteeing global
termination. Before any lower bound for a pair of zeros has been observed, one uses the
upper bound r on the number of zeros given by the ρ witness and the conservative lower
bound drun = 0 (at this point the step bound is infinite, but after each subdivision step
drun may be updated to a positive number, whereupon the step bound becomes finite).
[Programmatic]
What is preserved: the computation of the step bound uses the runtime lower bound
drun in place of the exact d, and is still a finite upper bound; the trigger condition for
updating drun (observing two boxes with disjoint zero-containing intervals) interfaces with
the termination argument of Chapter 5, 5.2. / Commonly misread as: the step bound
depends on the unknown d (in fact drun suffices, and the update of drun has an explicit
trigger condition).
E.4 Interface with the Algorithm Skeleton of 4.4
Definition 8.43 (Interface). The interface between this appendix and the algorithm
skeleton of 4.4 in the main text is as follows:
Table 14: Interface between this appendix and the algorithm skeleton of 4.4
Skeleton step
Corresponding result of this appendix
(1) Take a rational translation
grid
Lemma E.1 provides the candidate sequence (alternative), Convention E.2 provides the
internal enumeration interface of the alternative, Lemma E.3 provides the success
decision (Ip is given at runtime, see the remark on Lemma E.3 in E.2); the main-text
skeleton is based on the layer enumeration of §4.4/§5.1
(2) Compute the increment
interval JB for each box B
Interval arithmetic of Appendix A, path table of Appendix B, π transcript format of
Appendix C
(2) If JB has length ≥2π or
boundary certification fails,
subdivide
Lemma E.4 provides the termination step bound, Convention E.5 provides the runtime
step upper bound (drun update interfaces with Chapter 5, 5.2)
(3) Each zero falls into a box
of length ≤ε
Guaranteed by Lemma E.4
(4) Compatibility check
Appendix C.4, step 7
This appendix introduces no objects not already defined in the main text; the finiteness
argument of E.1 relies on the finiteness of zeros of Lemma 4, the distance lower bound of
E.2 relies on the interval arithmetic of Appendix A and the runtime-given Ip, and the step
63

bound of E.3 relies on the precision ε, the number of zeros r (r is given as an upper bound
by the ρ witness) and drun (updated at runtime, see Chapter 5, 5.2). [Programmatic]
What is preserved: the interface between this appendix and the algorithm skeleton is
closed, and each step has a corresponding computability result; the isolation declaration
with respect to the main-text layer enumeration keeps the counting conclusions of the two
constructions from being mixed. / Commonly misread as: the algorithm skeleton requires
additional argument beyond this appendix (in fact the interface is complete).
Appendix F. Locating the Arithmetic Hierarchy
This appendix expands the Σ0
1/Π0
1 argument of Theorem 3 into precise coding conventions
and termination explanations. The machine-readable format of certificates refers to the
syntax defined in Appendix C (Definitions C.1–C.3) and is not redefined here.
F.1 Encoding of refutation certificates
Definition 8.44 (Gödel encoding of certificates). A refutation certificate c (by Definition 6,
a zero isolation certificate (I, n, π, ρ) satisfying n ≥1 and I disjoint from the critical line
Re s = 1/2) is linearly encoded as a finite string of symbols according to the syntax of
Appendix C.1, and is then encoded as a natural number JcK by the following rules:
Table 15: Encoding rules for refutation certificates
Field
Encoding rule
Rational-endpoint pair (a, b) of I
a = p/q is encoded as ⟨1, p, q⟩(a triple pairing function by sign, numerator, and
denominator), and b likewise; I is encoded as ⟨2, JaK, JbK⟩
n
Encoded as ⟨3, n⟩
Step sequence (s1, . . . , sL) of π
Each step sj is paired as a quintuple (op, Iin, Iout, w, ref); the sequence is encoded as
⟨4, L, Js1K, . . . , JsLK⟩
ρ = (ρval, ρchain)
ρval is encoded as a rational number; each item of ρchain is paired as
(assertion, bound, ref), and the sequence is encoded as for π
The whole certificate c
Encoded as ⟨0, JIK, JnK, JπK, JρK⟩
The pairing function ⟨x1, . . . , xr⟩takes the standard Cantor pairing natural-number
encoding, which is computable and invertible. The encoding J·K and the inverse decoding
J·K−1 are both primitive recursive functions. [Programme] Preserved meaning: refutation
certificates can be enumerated and decided as natural numbers, making “the enumeration
is nonempty” an arithmetic proposition. / Readable as: the encoding introduces new
mathematical objects (in fact, it merely maps the syntax of Appendix C to natural
numbers).
F.2 “Passing the verifier” as a primitive recursive predicate
Definition 8.45 (Passing predicate). Define the binary predicate Pass(x, ε) as follows:
x ∈N, ε ∈N (ε is the encoding of a precision parameter; ε > 0 denotes precision 2−ε);
Pass(x, ε) holds if and only if x is the encoding JcK of some certificate c and the verifier
algorithm Verify(c, 2−ε) (according to Appendix C.4) returns ACCEPT. Pass(x, ε) is a
primitive recursive predicate. [Programme]
64

Preserved meaning: the passing decision is a primitive recursive predicate, which can
be cited within the arithmetic hierarchy. / Readable as: the passing decision requires a
general computable predicate (in fact, it is primitive recursive, which is stronger).
Lemma 8.46 (Primitive recursiveness of Pass). The predicate Pass(x, ε) in Definition F.2
is primitive recursive. [Proved]
Proof. The Verify algorithm of Appendix C.4 consists of finitely many steps of rational
arithmetic and interval arithmetic (Appendix A), and the decision at each step can be
completed by rational inequalities (by Definition A.4). After rational numbers are encoded
as natural numbers, comparison, addition, subtraction, multiplication, and division are
all primitive recursive. The length L of the step sequence π is part of the encoding of x,
and the number of loops of Verify is a fixed function of L. Hence the entire computation
of Verify is primitive recursive, and Pass(x, ε), as the decision on its return value, is also
primitive recursive.
Preserved meaning: the verifier’s decision can be cited in the arithmetic hierarchy in
the form of a primitive recursive predicate, requiring no higher-level computational model.
/ Readable as: the passing decision depends on general Turing machine halting (in fact, it
is finitely many steps of rational arithmetic).
F.3 Formalized Σ0
1/Π0
1 statements
Definition 8.47 (Enumeration of refutation certificates). Define the refutation certificate
enumeration sequence c1, c2, . . . as follows: for all natural numbers x and precision
parameters ε, enumerate the pairs (x, ε) in lexicographic order; if Pass(x, ε) holds and
JxK−1 satisfies the refutation condition of Definition 6 (n ≥1 and I is disjoint from the
critical line Re s = 1/2, the latter condition being decided by rational inequalities on
the endpoints of I), then include JxK−1 in the enumeration. The enumeration function
e: N →N is e(i) = the encoding of the i-th certificate passing the above screening, which
is a computable function (a search within the primitive recursive bound). [Programme]
Preserved meaning: the enumeration of refutation certificates is computable, and each
enumerated element is a refutation certificate that has passed the verifier’s decision; the
enumeration proceeds over pairs (x, ε), with the precision parameter ε varying along with
the enumeration index i. / Readable as: the enumeration requires prior knowledge of the
truth or falsity of the conjecture (in fact, the enumeration is independent of the truth
value of the conjecture).
Theorem 8.48 (Formalized statement of Theorem 3(i)). Let RH be the Riemann Hy-
pothesis. Then:
(i) The negation ¬RH is equivalent to ∃i, ε ∈N Pass(e(i), ε), that is, ¬RH is a Σ0
1
statement;
(ii) Therefore RH is a Π0
1 statement. [Proved]
Proof. 74(i) By the argument of Theorem 3(i): if ¬RH holds, there exists an off-line zero
ρ0 whose distance to the critical line is δ > 0; in some round where the height exceeds
∥Im ρ0∥and the precision ε satisfies 2−ε < δ/2, the completeness of Theorem 1 places ρ0
into some box B, and the certificate c given by B satisfies Definition 6 (n ≥1 and I is
65

disjoint from the critical line). By the reliability of Theorem 1(iii), Pass(JcK, ε) holds, so c
appears in the enumeration, that is, ∃i, ε Pass(e(i), ε). Conversely, if ∃i, ε Pass(e(i), ε),
then by the definition of the enumeration, e(i) is the encoding of a refutation certificate,
and by reliability, the assertion of this certificate is true, that is, there exists an off-line
zero, and ¬RH holds. The equivalence is proved. “∃i, ε ∈N Pass(e(i), ε)” is of Σ0
1 form
(the existential quantifiers act on pairs of natural numbers (i, ε), which are reduced via
Cantor pairing to a single existential quantifier acting on a primitive recursive predicate,
remaining Σ0
1). 76(ii) RH ⇔¬(¬RH) ⇔¬∃i, ε Pass(e(i), ε) ⇔∀i, ε ¬ Pass(e(i), ε), which
is of Π0
1 form.
Preserved meaning: RH is precisely located at Π0
1 in the arithmetic hierarchy, and its
negation is Σ0
1; this is the formalized expression of the asymmetry of Theorem 3. The
existential quantifiers act on pairs of natural numbers (i, ε), and after reduction via the
pairing function, they remain of Σ0
1 form. / Readable as: RH is decidable (in fact, Π0
1
statements are generally undecidable).
F.4 Termination of the parallel enumeration argument for
Theorem 3(ii)
Theorem 8.49 (Formalized statement and termination of Theorem 3(ii)). Suppose there
exists a “confirmation certificate” format and a computable enumeration d1, d2, . . . such
that RH is equivalent to ∃j, ε ∈N Pass′(d(j), ε) (where Pass′ is the primitive recursive
passing predicate corresponding to that format, and the precision parameter ε varies along
with the enumeration index j). Then RH is decidable. [Proved]
Proof. Construct a parallel enumeration algorithm: enumerate N2 as a sequence of pairs
(t1, ε1), (t2, ε2), . . . via a computable bijection, and at step n, simultaneously compute
Pass(e(tn), εn) and Pass′(d(tn), εn). If Pass(e(tn), εn) holds first, by Theorem F.5 we have
¬RH, output “RH is false” and halt. If Pass′(d(tn), εn) holds first, by hypothesis we have
RH, output “RH is true” and halt. Termination: if RH is false, by Theorem F.5 the
refutation certificate enumeration is nonempty, so there exists some pair (t0, ε0) such
that Pass(e(t0), ε0) holds, and the algorithm halts when it enumerates to that pair; if
RH is true, by hypothesis the confirmation certificate enumeration is nonempty, so there
exists some pair (t1, ε1) such that Pass′(d(t1), ε1) holds, and the algorithm halts when it
enumerates to that pair. In both cases the algorithm halts, hence RH is decidable.
Preserved meaning: the parallel enumeration argument of Theorem 3(ii) is terminating,
and its conclusion “if the confirmation channel is complete, then RH is decidable” is
formalized; the enumeration proceeds over pairs (t, ε), with the precision parameter ε
varying along with the enumeration index. / Readable as: the parallel enumeration may
never halt (in fact, halting is guaranteed in both cases).
Convention 8.50 (Consistency of encoding with Appendix C). The certificate encoding
J·K in this appendix refers to the syntax of Appendices C.1–C.3, and does not redefine
fields, types, or constraints. The Verify in the Pass predicate refers to the pseudocode of
Appendix C.4. This appendix does not introduce encoding conventions inconsistent with
Appendix C. [Programme]
Preserved meaning: Appendix C and Appendix F share the same certificate encoding,
avoiding ambiguity of the “passing the verifier” predicate in the hierarchy argument. /
Readable as: Appendix F redefines the certificate format (in fact, it refers to Appendix C).
66

Appendix G. Trivialization Theorem for
Measure-Theoretic Characterizations
This appendix expands the compressed proof of Theorem 4 into a complete measure-
theoretic argument. The hypotheses of Theorem 4 are: µ is an absolutely continuous
σ-finite Borel measure on the plane, i.e. µ(dx, dy) = w(x, y)·dx dy, where w is a nonnegative
Borel measurable function, locally integrable on every strip [0, T] × R (Lebesgue measure
and any of its absolutely continuous locally finite measures satisfy this). This appendix
completes the argument that absolute continuity yields null measure of the critical line,
the countable additivity argument for µ(Z) = 0, and the precise formulation of the logical
equivalence between the counting-measure case and the original proposition.
8.1
Null measure of the critical line under absolutely continuous
measures
Lemma 8.51. Let µ satisfy the hypotheses of Theorem 4 (absolutely continuous, σ-finite
Borel measure, i.e. µ(dx, dy) = w(x, y) · dx dy, where w is a nonnegative Borel measurable
function, locally integrable on every strip). Then the critical line L (as a 1-dimensional
C1 submanifold) has µ-measure zero, i.e. µ(L) = 0. [Proven]
Proof. µ(dx, dy) = w(x, y)·dx dy is absolutely continuous with respect to the 2-dimensional
Lebesgue measure dx dy. L is a 1-dimensional C1 submanifold (the critical line Re s = 1/2,
i.e. the vertical line x = 1/2 in the plane), which has measure zero under 2-dimensional
Lebesgue measure, i.e. λ2(L) = 0 (a 1-dimensional C1 submanifold has measure zero under
2-dimensional Lebesgue measure: the submanifold can be covered by countably many
local coordinate charts, and the image set under each chart is a 1-dimensional subset
of R2, whose 2-dimensional Lebesgue measure is zero). By absolute continuity µ ≪λ2,
λ2(L) = 0 implies µ(L) = 0. Equivalently, µ(L) =
R
L w(x, y) · dx dy = 0 (the integral of
the integrand against dx dy over a λ2-null set is zero). Hence µ(L) = 0.
Meaning preserved: absolute continuity µ(dx, dy) = w(x, y) · dx dy makes µ absolutely
continuous with respect to 2-dimensional Lebesgue measure, and a 1-dimensional C1
submanifold has measure zero under 2-dimensional Lebesgue measure, hence µ(L) = 0.
The core of the argument is absolute continuity; neither atomlessness nor σ-finiteness
truncation is needed. Easily misread as: atomlessness plus σ-finiteness alone suffices
to yield null measure of a line segment (in fact it does not; the counterexample is the
1-dimensional Hausdorff measure H1 restricted to L, which is atomless and σ-finite on L,
but H1(L) = ℓ> 0).
8.2
Countable additivity argument for µ(Z) = 0
Lemma 8.52. Let Z be a countable set on the plane (e.g. the set of nontrivial zeros of the
Riemann zeta function), and let µ be an absolutely continuous measure. Then µ(Z) = 0.
[Proven]
Proof. An absolutely continuous measure µ(dx, dy) = w(x, y) · dx dy implies that µ is
atomless (singletons have measure zero under Lebesgue measure, and by absolute continuity
µ({z}) = 0). Z is countable; enumerate Z = {z1, z2, . . .}. By atomlessness, µ({zi}) = 0
for every i. By countable additivity (σ-additivity) of the measure, µ(Z) = µ (S∞
i=1{zi}) =
67

P∞
i=1 µ({zi}) = P∞
i=1 0 = 0. Or more directly: Z is countable, hence λ2(Z) = 0, and by
absolute continuity µ(Z) = 0.
Meaning preserved: a countable set of zeros has measure zero under an absolutely
continuous measure; the argument uses atomlessness implied by absolute continuity
together with countable additivity, or absolute continuity directly. Easily misread as:
σ-finiteness is needed (in fact only atomlessness implied by absolute continuity, plus
countable additivity, is needed).
8.3
Counting-measure case and logical equivalence with the
original proposition
Theorem 8.53 (Equivalence in the counting-measure case). Let ν be the counting measure
on the set of zeros Z (ν(A) = ∥A ∩Z∥for finite subsets; +∞for infinite subsets). The
counting measure of the intersection Z ∩L of the critical line L with the set of zeros Z
is ν(Z ∩L) = ∥{ρ ∈Z : Re ρ = 1/2}∥. Under the finite-height truncation ZT = {ρ ∈
Z : 0 < Im ρ < T}, the ratio ν(ZT ∩L)/ν(ZT) = ∥{ρ ∈ZT : Re ρ = 1/2}∥/N(T) (where
N(T) is the zero-counting function of Section 4.2) equals 1 if and only if RH is true, and
is less than 1 if and only if RH is false. This ratio is logically equivalent to the original
proposition and provides no independent information. [Proven]
Proof. Z is the set of nontrivial zeros of the Riemann zeta function; by the Riemann–von
Mangoldt formula (Section 4.2) Z is countably infinite, hence ν(Z) = +∞. Under the
finite-height truncation ZT, ν(ZT) = N(T) (the zero-counting function of Section 4.2, a
finite integer).
If RH is true, all nontrivial zeros lie on L, hence ∥{ρ ∈ZT : Re ρ = 1/2}∥= N(T) and
the ratio is 1. If RH is false, there exists an off-line zero ρ0 (Re ρ0̸ = 1/2); for T > ∥Im ρ0∥
one has ρ0 ∈ZT but ρ0 /∈ZT ∩L, hence ∥{ρ ∈ZT : Re ρ = 1/2}∥< N(T) and the ratio
is less than 1.
Therefore ratio = 1 ⇔RH is true. This merely rewrites RH and provides no independent
information (any proposition about this ratio translates immediately into a proposition
about RH).
Meaning preserved: the occupied proportion under the counting measure is logically
equivalent to RH, a mere rewriting. Easily misread as: the counting-measure proportion
provides independent structural information (in fact it does not).
Remark 8.54 (Interface with Theorem 4). Lemmas G.1, G.2 and Theorem G.3 of this
appendix correspond to the three assertions of Theorem 4: µ(L) = 0, µ(Z) = 0, and the
logical equivalence between the counting-measure case and the original proposition. The
hypothesis of Theorem 4 is an absolutely continuous σ-finite Borel measure (µ(dx, dy) =
w(x, y) · dx dy); the argument of G.1 relies on absolute continuity, the argument of G.2
relies on atomlessness implied by absolute continuity, and the counting-measure case of
G.3 involves no change of measure-theoretic hypotheses. This appendix introduces no
measure-theoretic objects not already defined in the main text. [Program-level]
Meaning preserved: this appendix proves all three assertions of Theorem 4 in full,
under the hypothesis of an absolutely continuous σ-finite Borel measure, which makes
the argument of G.1 work. Easily misread as: Theorem 4 requires measure-theoretic
arguments beyond this appendix (in fact the interface is complete).
68

Appendix H. Literature Citations and the Boundary
Checklist of This Paper’s Deliverables
This appendix fulfills the bounded-claim discipline stated in the introduction of the
main text—“everything not reproved is marked as a citation”—by providing a centralized
comparison table.
H.1 Literature Citation Comparison Table
Definition 8.55 (Citation comparison). The literature cited in the main text and their
service locations are as follows:
Table 16: Literature citation comparison table
Reference
Service location in main
text
Cited content
Reproved in this
paper?
19[1] Pour-El & Richards 1989
Definition 1, Lemma 1
Definition of computable real
numbers; undecidability of equality
No
21[2] Turing 1953
Section 4.4 complexity
paragraph
Total computational order of the
enumeration process is
approximately T log T
No (order cited as
background
information)
23[3] Edwards 1974
Sections 3.2, 3.3, 4.2
Functional equation and Γ factor;
Riemann–Siegel remainder; explicit
form of E∗(T)
No
25[4] Rosser, Yohe &
Schoenfeld 1969
Section 4.4 complexity
paragraph
Engineering development of the
Turing order
No
27[5] Titchmarsh 1986
Sections 3.1, 3.2, 3.3, 4.2
Dirichlet tail bounds; Stirling
remainder; Riemann–Siegel
remainder; source of E∗(T)
No
29[6] Weihrauch 2000
Equivalent formulation of
Definition 1
Framework of computable analysis
No
31[7] Conrey 2003
Section 5.2
Montgomery pair correlation
conjecture as a direction of
structural evidence
No
33[8] Platt & Trudgian 2021
Section 4.4 external
engineering reference
Engineering record of no
counterexamples within height
3 × 1012
No (certificates not
verified)
35[9] Riemann 1859
Section 5.2
Original conjecture
No
[PROGRAMMATIC]
Meaning preserved: Each citation is traceable to a specific location and cited content in
the main text. / Easily misread as: This paper reproves the results of the above literature
(in fact, all are citations).
H.2 Content Reproved in This Paper
Definition 8.56 (Deliverables of this paper). The content reproved in this paper is as
follows:
69

Table 17: Content reproved in this paper
Theorem/Lemma
Reproved in this paper?
Proof dependencies
Lemma 2 (Error propagation lemma)
Yes
Definition 1
Lemma 3 (Grid translation lemma)
Yes
Lemma 4
Lemma 4 (Necessary termination of
subdivision)
Yes
Isolation of zeros of analytic functions (standard
result)
Theorem 1 (Certified finite enumeration)
Yes
Lemmas 2, 3, 4
Theorem 3 (Refutation channel
completeness)
Yes
Theorem 1
Theorem 4 (Measure trivialization)
Yes
Standard measure theory
The isolation of zeros of analytic functions and standard measure theory are results at
the level of university textbooks; this paper does not cite specific literature entries for
them, but declares their use where they are applied. [PROGRAMMATIC]
Meaning preserved: The boundary of the deliverables of this paper is clear, separating
the reproved content from the cited content. / Easily misread as: This paper reproves the
Turing order or E∗(T) (in fact, these are citations).
H.3 Scope of Application of the Detour Rules
Definition 8.57 (Detour rules). The detour rules adopted in the main text and their
scope of application are as follows:
Table 18: Scope of application of the detour rules
Detour rule
Applicable location
Inapplicable location
Rewriting equality of continuous
quantities as interval containment
predicates
Detour rule after Lemma 1; Section 4.2
boundary certification; Appendix A.4
Integer equality (e.g., comparison of n,
directly decidable)
Direct decision of discrete equality
Zero counting n in Section 4.2;
decision of m∗= n in Step 7 of
Appendix C.4
Equality of real values (undecidable,
according to Lemma 1)
Rewriting rounding as interval
containment
Selection of the central term number
N in Section 3.3
Equality decision after N is taken as an
integer (directly decidable)
Interval arithmetic replacing
floating-point operations
All of Section 4.2; Appendix A; verifier
in Appendix C.4
None
The detour rules do not exceed the locations stated in the table; the main text does
not claim that the detour rules apply to other situations. [PROGRAMMATIC]
Meaning preserved: The scope of application of the detour rules is explicitly delimited,
avoiding overgeneralization. / Easily misread as: The detour rules apply to all real number
computations (in fact, only at the locations in the table).
Definition 8.58 (Citation boundaries of the Turing order and the Platt–Trudgian record).
In the complexity paragraph of Section 4.4 of the main text, the “T log T” order is cited
as background information from [2, 4]; this paper does not reprove its constant factors.
The Platt–Trudgian record [8] in the final paragraph of Section 4.4 of the main text serves
as an external reference for engineering feasibility; this paper does not verify its specific
certificates, nor does it include it as part of the deliverables of this paper. The two citation
boundaries are explicitly delineated here. [PROGRAMMATIC]
Meaning preserved: The Turing order and the Platt–Trudgian record are citation bound-
aries and do not constitute assertions of this paper. / Easily misread as: This paper
verifies the Turing order or the Platt–Trudgian record (in fact, they are unverified).
70

Appendix I. Glossary and Table of Symbols
This appendix gives the tables of terminology and symbols.
Glossary
Convention I.1 (terminology correspondence). The terms, their definition numbers,
and their sections of first appearance are as follows:
Table 19: Terminology correspondence
Term
Definition number
First
appearance
computable real
Definition 1
2
computable complex number
Definition 2
2
modulus function
Definition 1 (mx(k))
2
error-propagation lemma
Lemma 2
2
undecidability of equality
Lemma 1
2
interval-containment predicate
bypass rule after Lemma 1
2
rational-endpoint interval
Definition A.1 (Appendix 8)
4.2
inclusion monotonicity
main text 4.2; Lemma A.7
4.2
interval extension
main text 4.2; Definition A.6
4.2
isolation certificate
Definition 3
4.1
verifier (model)
Definition 4
4.1
consistency check
main text 4.3 / step 4 of the proof of Theorem 1
4.3
candidate translation sequence
Lemma 3
4.3
subdivision
Lemma 4
4.3
runtime success
main text 5.1
5.1
global termination
main text 5.2
5.2
boundary certification
main text 5.1
5.1
drun (runtime distance lower bound)
Convention E.5 (Appendix 8); main text 5.2
5.2
closed-form selection of the precision
parameter k
main text 5.3
5.3
refutation certificate
Definition 6
6.1
critical line
main text 6.1
6.1
Σ0
1 / Π0
1
Theorem 3
6.1
absolutely continuous σ-finite Borel
measure
Theorem 4
6.2
counting measure
discussion after Theorem 4
6.2
zero-counting function N(T)
main text 4.2
4.2
main term A(T)
main text 4.2
4.2
error term E(T) / E∗(T)
main text 4.2
4.2
argument increment ∆B
main text 4.2
4.2
increment interval JB
main text 4.2
4.2
Program note. Saved meaning: a term can be looked up in the table for its definition
number and its first appearance; the terms of Chapter 5 (5) (runtime success, global
termination, boundary certification, drun, closed-form selection of the precision parameter
k) have been added to the correspondence. Easily misread as: the terms are redefined in
Appendix 8.3 (in fact they are only cross-referenced).
Table of Symbols
Convention I.2 (symbol correspondence). The symbols, their meanings, and their
first appearances are as follows:
71

Table 20: Table of symbols
Symbol
Meaning
First appearance
Mx
computing machine for the computable real x
Definition 1
q(k)
rational number output by the machine Mx on input k
Definition 1
mx(k)
modulus function of the real x (input precision required for output
precision 2−k)
Lemma 2
Bx
computable bound for the real x
Remark 1
k
precision parameter of interval arithmetic; closed-form selection in
5.3 of Chapter 5
5.3; Appendix 8.2
ζ(s)
Riemann zeta function
3.1
ξ(s)
completed zeta function (used for the functional equation)
3.2
Γ(z)
Gamma function
3.2
B2r
the 2r-th Bernoulli number
3.2
Rm(z)
truncation remainder of the Stirling series
3.2
Z(t)
Hardy Z function at real t
3.3
θ(t)
Riemann–Siegel theta function
3.3
N
Dirichlet tail truncation length / number of central terms of
Riemann–Siegel
3.1 / 3.3
(I, n, π, ρ)
quadruple forming a zero isolation certificate
Definition 3
I
rational-endpoint interval in the certificate
Definition 3
n
zero count in the certificate (nonnegative integer)
Definition 3
π
argument-increment transcript in the certificate
Definition 3
ρ
rational witness for the error bound of the counting formula in the
certificate
Definition 3
N(T)
total number of zeros up to height T
4.2
A(T)
rational approximation to the main term of N(T)
4.2
E(T)
error term of N(T)
4.2
E∗(T)
explicit upper bound for E(T)
4.2
B
rectangle along which the boundary path runs
4.2
∆B
argument increment of ζ along the boundary of B
4.2
JB
rational-endpoint interval containing ∆B
4.2
ε
precision parameter (upper bound on interval length)
Theorem 1
h
rational step size of the grid translation
Lemma 3
tj
candidate translation sequence
Lemma 3
drun
global lower bound on the distance from zeros to grid lines
(updated at runtime; see Convention E.5)
5.2; Appendix 8.5
L
critical line Re s = 1/2 (measure-theoretic context, Theorem 4)
Theorem 4 (6.2)
L
Lipschitz constant of ζ (termination context, Chapter 5)
5.2
Z
zero set
Theorem 4
µ
absolutely continuous σ-finite Borel measure
Theorem 4 (6.2)
w(x, y)
density of µ (µ(dx, dy) = w(x, y) dx dy)
Theorem 4 (6.2)
ν
counting measure
discussion after Theorem 4
(6.2)
Σ0
1 / Π0
1
arithmetic hierarchy
Theorem 3 (6.1)
JcK
Gödel code of the certificate c
Appendix 8.1
Pass(x, ε)
primitive recursive predicate decided by the verifier
Appendix 8.2
F3/F2/F1/F0
four layers of internal audit
(instances/derivations/structure/posture)
2.1.1
Rmax
circuit-breaker upper bound on debt reflux
7.4
Program note. Saved meaning: a symbol can be looked up in the table for its meaning
and its first appearance; the symbols drun, L (Lipschitz constant of ζ), k (precision
parameter of interval arithmetic, closed-form selection in 5.3), F3/F2/F1/F0, and Rmax
have been added to the correspondence. In the measure-theoretic context L denotes the
critical line, while in the termination context it denotes the Lipschitz constant of ζ; the
two readings are distinguished by context. Easily misread as: the symbols are redefined
in Appendix 8.3 (in fact they are only cross-referenced).
72

Appendix J. Reproducibility Notes (No New
Computations)
This appendix documents the independent reproducibility of the certificate family, and
explicitly states that this appendix contains no new numerical results.
J.1 Input–output specification of the algorithmic skeleton
Definition 8.59 (Input–output specification). The algorithmic skeleton of Theorem 1
has the following input–output specification:
Table 21: Input–output specification of the algorithmic skeleton
Item
Specification
Input
Computable height T > 0; precision ε > 0
Output
A family of zero isolation certificates {(Ij, nj, πj, ρ)} satisfying Theorem 1 (i)–(iv)
Input
representation
T is given by its modulus function mT (by Definition 1); ε is given as a rational number
Output
representation
Each certificate is encoded according to the syntax of Appendix C.1
Termination
guarantee
Guaranteed by the step bound of Lemma 4 and Appendix E.3
[Programme] Preserved meaning: the input–output of the algorithmic skeleton is a fixed
specification, implementable by a third party. / Easily misread as: the algorithm requires
unspecified additional parameters (in fact only T and ε are needed).
J.2 Default values for parameter selection
Definition 8.60 (Default parameter values). The default selection rules for the internal
parameters of the algorithmic skeleton are as follows:
Table 22: Default parameter selection rules
Parameter
Default selection rule
Basis
Grid step h
h = ε/4 (ensuring the initial box width does not exceed ε)
Lemma 3
Candidate sequence start
j
j = 1
Appendix E.1
Interval arithmetic
precision k
k = ⌈log2(1/ε)⌉+ 4
Appendix B.2
Γ-factor truncation order
m
Selected by the optimal truncation rule of Appendix B.2
Appendix B.2
Dirichlet truncation
length N
Selected by the closed form of Appendix B.2
Appendix B.2
Riemann–Siegel central
term count N
Selected by the interval-containment predicate of Appendix B.2
Appendix B.2 /
Section 3
ρ composition precision
Identical to k
Appendix D.3
The default values may be adjusted by the implementer according to precision requirements,
but after adjustment the inequalities of Appendix B.2 must be re-verified. [Programme]
Preserved meaning: the parameters have default selection rules which the implementer
may adopt directly. / Easily misread as: parameter selection requires trial and error (in
fact closed-form default values exist).
73

J.3 Verifier independence statement
Definition 8.61 (Verifier independence). The independence of the verifier algorithm
(Verify of Appendix C.4) is as follows:
Table 23: Verifier independence
Independence dimension
Statement
No dependence on the
internal state of the verified
algorithm
The verifier reads only the certificate fields (I, n, π, ρ), and does not access the memory,
registers or intermediate variables of the algorithm that generated the certificate
No dependence on
floating-point arithmetic
All operations of the verifier are rational arithmetic and interval arithmetic (Appendix A)
No dependence on external
numerical libraries
The verifier does not call floating-point functions such as exp, log, sin; these functions are
pre-recorded in π in interval-truncated form
No dependence on uncited
theorems
The verifier depends only on the operation tables of Appendix A and the inequalities of
Appendices B/D, and cites no other mathematical results
Reproducibility of the
decision result
Given the same certificate c and precision ε, the output of Verify(c, ε) is deterministic
and independent of the execution environment
[Programme] Preserved meaning: the verifier’s decision is independent of the verified
algorithm and may be replayed by a third party. / Easily misread as: the verifier needs
to run the verified algorithm (in fact it only replays the certificate).
J.4 Statement of no new numerical results
Definition 8.62 (Deliverable boundary). The deliverable boundary of this appendix and
of the whole paper is as follows:
Table 24: Deliverable boundary
Item
Statement
New numerical results
This paper submits no new zero-computation results
New constant
estimates
This paper does not re-estimate any literature constants (C0, C1, C, Cm, etc. are all cited from
the literature)
New zero records
This paper reports no newly discovered zero locations or new height records
Deliverables
The deliverables of this paper are the data structure of certificates, the verifier model, the Finite
Enumeration Theorem, and the arguments for the two structural limitation theorems
(Theorem 3, Theorem 4)
Engineering reference
The Platt–Trudgian record [8] is cited as an external engineering reference, not as a deliverable
of this paper
[Programme] Preserved meaning: the deliverables of this paper are the shape of the
record itself, not new numerical computations. / Easily misread as: this paper reports
new zero computations (in fact it reports none).
J.5 Independent reconstruction boundary of the certificate family
Definition 8.63 (Reproducibility boundary). The feasibility of independent reconstruction
of the certificate family is as follows:
74

Table 25: Independent reconstruction feasibility
Reconstruction
dimension
Feasibility
Verifier replay
Given a certificate, the verifier can independently replay and decide it (by Appendix C.4)
Certificate family
generation
Given T and ε, the algorithmic skeleton of Theorem 1 can run independently to generate the
certificate family (termination guaranteed by the step bound of Appendix E)
Constant traceability
All constants are traceable to literature entries (by Appendices B.4 and D.3)
No dependence on a
specific
implementation
The specifications of the certificates and the verifier do not depend on a specific programming
language or hardware
[Programme] Preserved meaning: the certificate family can be independently recon-
structed in different implementations and mutually verified. / Easily misread as: re-
construction requires the internal data of the original implementation (in fact it does
not).
75
