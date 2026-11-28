Semantic Grounding 8; The Limits of Finite
Verification: One-Sided Channels, Tail Violations, and
Error Closure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 26, 2026
Abstract
Reading “verified up to some height” as “close to a proof” is the most common
level confusion surrounding major mathematical conjectures. This paper gives that
confusion a strict form at three levels.
The first level is logical: finite verification of a universal statement constitutes only
a one-sided channel — a single counterexample suffices to refute, whereas arbitrarily
many positive instances do not constitute confirmation, and this asymmetry is
captured by the semi-decidability theorem [PROVED]. The second level is topological:
in any configuration space admitted by a verification state in which no counterexample
has yet been found, the configurations exhibiting a violation in the tail form a
residual set, that is, violation is generic in the sense of Baire category [PROVED];
its empirical location is carried by the sign changes of π(x) −li(x) and by the
logarithmic-scale density of the zero count, Littlewood-type phenomena are the
extreme empirical demonstration of this topological structure, and the applicability
of the genericity reading to a concrete object is governed by the bridging condition
[PROGRAMMATIC]. The third level is constructive: the truncated explicit formula
theorem shows that if the critical-line hypothesis holds for |γ| ≤T, then ψ(x) = x +
O(√x log2 T)+O(x log2(xT)/T), and taking T = √x gives ψ(x) = x+O(√x log2 x),
of the same order as the classical von Koch bound for ψ under the Riemann
hypothesis [PROVED, conditional form]; von Koch’s original 1901 theorem is stated
as π(x) = Li(x) + O(√x log x), and the one-logarithm gap between the ψ form and
the π form is borne by the elementary conversion between the Chebyshev function
and the prime-counting function, not by any cost of the truncation method.
Only when verification comes with an error bound that is statable, recomputable,
and whose extrapolation does not rest on an assumption that the unverified region
is identically distributed does verification turn into a conditional conclusion. On this
basis the paper distinguishes three classes of statement — unconditional theorems,
conditional theorems, and finite verification — and argues that the precise referent
of “insufficient tools” is the absence of a closable error argument, not a shortage of
computing power.
Methodologically, every numbered statement in this paper carries one of three
labels: [PROVED] means a complete proof chain exists, [MEASURED] means a
numerical observation that is evidence and not theorem, [PROGRAMMATIC] means
a conjecture or a plan that, unless annotated otherwise, is not cited by downstream
1

arguments. At present zero verification has advanced to height 3 × 1012, covering
about 1.3 × 1013 zeros [MEASURED, evidence and not theorem].
Keywords: finite verification; one-sided falsifiability; Littlewood’s theorem; explicit
formula; Baire category; error closure
1
Introduction
Concerning the Riemann Hypothesis, a common remark in public discussion runs: more
than a trillion zeros have been verified, so the conjecture is very likely true. The first
half of this remark is fact, the second half is inference, and the step connecting the two
requires careful scrutiny. This article shows that this step fails logically, and that the
failure has a precise structural form; Littlewood’s theorem on the repeated sign changes
of π(x) −li(x) in the history of mathematics exhibits, in an extreme empirical form, the
scale of this structural form in a genuine number-theoretic problem.
The first level is the logical skeleton. The Riemann Hypothesis asserts that all nontrivial
zeros of the ζ-function lie on the critical line; writing P(T) for the statement “all nontrivial
zeros with imaginary part at most T lie on the critical line,” the conjecture is equivalent to
P(T) holding for all T. Finite verification delivers P(T0) at one specific T0, and this does
not imply P(T) for T > T0. This asymmetry is characterized by the one-sided channel
theorem: let A(n) be a decidable predicate; then the falsification channel exists and is
reliable—a counterexample found at some location halts and outputs a refutation; the
confirmation channel does not exist—no algorithm can halt and output confirmation for
every true universal statement [PROVED]. Finitely many positive instances only exclude
the possibility that a counterexample lies within the already verified range; two worlds,
one in which the records agree throughout the range and the global truth value is opposite,
coexist logically forever. This level depends on no specific mathematical object; it writes
the boundary between “verification” and “proof” as a classification of halting behavior.
The second level is empirical demonstration and a structural reading. Numerically,
π(x) < li(x) holds persistently throughout the computable range, but Littlewood proved in
1914 that π(x) −li(x) changes sign infinitely often, thereby refuting the universal intuition
“π(x) < li(x) for all x” [PROVED]; the sign-change locations are finite but enormous,
beyond any direct computation. Subsequently Skewes gave explicit upper bounds for the
first sign-change location, first under the Riemann Hypothesis and then unconditionally,
both of triple exponential form; Bays and Hudson in 2000 improved the upper bound to no
more than 1.398 × 10316 [PROVED]—these bounds are existential localization, answering
“before where does the sign change occur,” not “where exactly does the first sign change
occur.” On the topological side, this article proves: in the configuration space admitted
by any fixed verification state, the objects into which a violation is implanted at a higher
location form a dense open set, and the objects with no violation ever form a meager set,
i.e., tail violation is generic in the sense of Baire category [PROVED]; the applicability
of this reading to the actual zero configuration of ζ depends on an explicitly registered
bridging condition, whose full validity is an open structural problem [PROGRAMMATIC].
The function of the Littlewood counterexample is thereby fixed: it does not strengthen
the logical conclusion but excludes the escape route “a violation is possible but would
not actually occur,” as an empirical demonstration. Sign-change phenomena of this kind
have a systematic form in the broader arithmetic statistics, the Chebyshev bias being
one example [PROGRAMMATIC contextual reference] [10]; for the overall picture of the
2

conjecture and known progress, the survey by Conrey gives an authoritative account [11].
These two items are cited as extended context and participate in no proof step of this
article.
The third level is the constructive answer: what additional delivery upgrades verification
into a conclusion. The answer is the error closure. The truncated explicit formula theorem
gives: if the critical-line hypothesis holds for |γ| ≤T, then
ψ(x) = x + O(√x log2 T) + O
x log2(xT)
T

,
and taking T = √x yields ψ(x) = x+O(√x log2 x), the ψ-form of the von Koch type error
term [PROVED, conditional form]; this magnitude is of the same order as the classical
bound for the ψ-function under the Riemann Hypothesis, von Koch’s original theorem
being stated as π(x) = Li(x) + O(√x log x), and the difference of one logarithmic factor
between the ψ-form and the π-form belongs to the elementary conversion between the two
functional forms, not to a loss of the truncation method (Chapter 7 gives the calibration);
the digit-by-digit checking of the error constants is engineering work, evidence rather
than theorem. There are four criteria. First, statability: the error bound attached to
the verification must be writable as an explicit function of the verification parameter,
rather than merely asserting “there exists some error.” Second, recomputability: the
constants and the functional form in the error bound must be step-by-step recomputable
from known results independent of the proposition to be proved, with black-box estimates
disallowed. Third, legitimacy of the extrapolation direction: the inferential step from
finite zero information to arithmetic conclusions must not use in reverse the channel “finite
zero information ⇒all zero information,” which is closed in Chapter 2 and Chapter 4; the
remainder estimate must not circularly presuppose the proposition to be proved. Fourth,
explicitness of the spatial inclusion relation: between the configuration space covered by
the verification and the zero configuration space on which the extrapolation depends, an
explicit inclusion or approximation relation must be stated. These four criteria do not
depend on the genericity of the topological level; the function of genericity is to exclude
escape routes, not to supply premises for extrapolation; an error bound can amplify the
local content of a verification into a conditional arithmetic conclusion, but cannot turn a
one-sided channel into a two-sided channel; this is the boundary of the criteria.
Accordingly, statements about the conjecture fall into three classes: unconditional
theorems, conditional theorems, and finite verification, of different strengths and not
interchangeable. A conditional theorem has the form “the conjecture implies a certain
conclusion”; its material implication is automatically true when the premise is false, so
its quantity provides no inductive information about the truth value of the premise;
treating conditional theorems as evidence and treating verification height as progress
toward proof are both level confusion. The accurate referent of “tool inadequacy” is also
not that machines are not fast enough, but that theory has not yet delivered a closable
argument shape—the uniformization of zero exclusion estimates, the control of explicit
formula remainders over short intervals, the transfer of statistical hypotheses to individual
conjectures, and the bridging between the generic configuration space and the actual zero
configuration all belong to this class; translating the gap into a computing-power problem
directs investment toward directions that will not produce proofs.
Methodologically, this article adheres to three disciplines: logical statements and
empirical statements are stated on separate levels; every verification is interrogated as
to whether its decision channel is one-sided or two-sided, closed or open; all quantitative
3

assertions are assigned one of three identities—whoever has a complete proof chain
carries [PROVED], whoever is numerically observed carries [MEASURED] with the
note that it is evidence rather than theorem, whoever is a conjecture or a plan carries
[PROGRAMMATIC] and is not cited by downstream arguments beyond the label. This
article is a pure theory manuscript and advances no predictive assertion that would need
to be scored on a real-time external ledger; the legitimate value of verification height lies
in excluding counterexamples and testing algorithms, and its returns should be priced as
a one-sided channel. This article sets a statable, recomputable standard for the upgrade
of verification; by the same discipline, all quantitative assertions of this article must first
pass an internal audit before delivery, the audit procedure and results being given in
Chapter 7.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
The One-Sided Channel: The Logical Structure of
Finite Verification
The task of this chapter is to make one intuition precise: finite verification of a universal
statement constitutes only a one-sided channel—a single counterexample suffices to falsify,
while arbitrarily many positive instances do not constitute confirmation. This asymmetry
is not an empirical generalisation but a decidable logical structure. This chapter states
the theorem that characterises it and writes out, item by item, the conditions under which
the theorem applies to the Riemann Hypothesis. The statement and proof of the theorem
are self-contained and do not depend on any constructive result of later chapters; the
discussions of tail violation and error closure in later chapters take the logical conclusions
of this chapter as their premise, not as an object still to be strengthened.
2.1
Locating the problem
Consider a universal statement of the form “for all objects satisfying a certain condition,
a certain predicate holds”. What finite verification does is: within some bounded range,
check the predicate one by one and find no counterexample. The question is what relation
this verification result bears to the truth value of the universal statement.
A common inference is: since no counterexample has been found within an extremely
large range, the universal statement is “very likely” true. What this chapter will show is
that this step of inference is not logically a “weaker form” but has no truth-value decision
channel at all. This is not a denigration of verification work. Pushing the one-sided
channel to a very great height requires precise algorithms and rigorous error control, and
its value is real; but the exact location of this value must be written clearly, otherwise
the distance between “verification height” and “approaching proof” will be systematically
underestimated.
2.2
Universal statements and decidable predicates
First fix the form of the statement. Let A(n) be a decidable predicate, that is, for each
natural number n there exists an algorithm that halts within finitely many steps and
decides whether A(n) is true or false. Consider the universal statement P ≡∀n A(n). The
4

Riemann Hypothesis can be encoded into this form: take P(T) to be “all nontrivial zeros
with imaginary part not exceeding T lie on the critical line”, restrict T to natural numbers,
and note that the discreteness of the imaginary parts of the zeros and the absence of finite
accumulation points guarantee that the universal statement over natural numbers T is
equivalent to the universal statement over real T. The decision of P(T) for a fixed T is a
finite computation: an upper bound for the zero-counting function gives an upper bound
on the number of zeros below height T, and it suffices to verify one by one whether the
real part of each zero equals 1/2. Hence P(T) is a decidable predicate, and the Riemann
Hypothesis is equivalent to the universal statement “for all natural numbers T, P(T)
holds”.
A direct consequence of this encoding is that for any concrete T0, the truth value of
P(T0) can be determined within finitely many steps. The currently known verification
result—zero verification advanced to height 3 × 1012, covering approximately 1.3 × 1013
zeros (estimated by the zero-counting function)—asserts that P(3 × 1012) is true. This
point is a factual statement and is not in dispute. The dispute is whether any logical
implication holds between this factual statement and the universal statement.
2.3
The one-sided channel theorem
Theorem 2.1 (One-sided channel theorem). PROVED Let A(n) be a decidable predicate
and P ≡∀n A(n). Then:
(i) A falsification channel exists. If there exists n0 such that A(n0) is false, then P is
false, and this decision can be reliably completed within finitely many steps.
(ii) A confirmation channel does not exist. There is no halting algorithm which, on input
the encoding of P, outputs “true” and halts when P is true, and outputs “false” and
halts when P is false.
(iii) Finite records do not determine universal truth values. For any natural number N,
there exist predicates A and B such that for all n ≤N, A(n) and B(n) have the
same truth value, while ∀n A(n) is true and ∀n B(n) is false.
Preserved meaning: the result of finite verification only excludes counterexamples
within the verified range and makes no assertion beyond that range.
Easily misread as: since there is no counterexample within the verified range, the
universal statement is “more likely” true.
Proof. (i) This follows directly from the decidability of A: the computation deciding that
A(n0) is false takes finitely many steps, and A(n0) being false means ∀n A(n) is false.
(ii) Use the standard argument that “if the truth set is semi-decidable and the falsity
set is semi-decidable, then the truth set is decidable”. First clarify the meaning of “falsity
set”: the falsity set of P is {encoding of P : P is false}. For a statement of the form
∀n A(n), P is false if and only if there exists n such that A(n) is false; enumerate n and
test A(n), and if a false value is encountered, halt and output “false”. Hence the falsity
set is semi-decidable. Now suppose there exists an algorithm M satisfying the conditions
in the statement of the theorem: it halts and outputs “true” for true P, and halts and
outputs “false” for false P. Then the truth set is semi-decidable (given directly by M),
and the falsity set is also semi-decidable (given by the enumeration above). A set that is
both semi-decidable and co-semi-decidable is decidable. But the truth set of statements
5

of the form ∀n A(n) is undecidable—this is the standard encoding of the halting problem:
take A(n) to be the negation of “the computation does not halt at step n”, then the truth
value of ∀n A(n) is equivalent to the negation of a certain halting problem, and the latter
is undecidable. Contradiction. Hence no M satisfying the conditions exists.
One easily overlooked detail must be made explicit here: the algorithm negated by
theorem (ii) is a two-sided decision algorithm that gives correct decisions for both true
and false statements. If one only requires output “true” for true statements and permits
non-halting or incorrect output for false statements, such an algorithm may exist (the
truth set is semi-decidable), but that does not constitute a “decision”. Theorem (ii) states
the non-existence of a two-sided decision, and the proof uses precisely the conjunction of
the two-sided assumption with the asymmetry of semi-decidability. The two are consistent.
(iii) Take B(n) to be: B(n) ≡A(n) when n ≤N; B(N + 1) takes the truth value
opposite to A(N + 1) when n = N + 1; and B(n) takes a definition making the whole false
(for example B(n) ≡false) when n > N + 1. Then A and B agree on the first N records,
while ∀n A(n) and ∀n B(n) have opposite truth values. This completes the proof.
The substantive content of theorem (iii) is: any finite verification record is logically
compatible with another world that agrees within the range but has the opposite overall
truth value. This does not say that the two worlds are epistemically equally credible,
but that the finite record itself does not constitute evidence distinguishing them. The
one-sidedness of the falsification channel lies in: once a counterexample appears, the world
is uniquely determined; no matter how many positive instances accumulate, the world is
not uniquely determined.
Universal statement P
≡
∀n A(n), with A(·) a decidable predicate
A finite search produces
n0 with ¬A(n0)
P is false, and the decision is
reached in finitely many steps
A finite record: A(n)
true for every n ≤N
No halting algorithm decides P;
for every N some B agrees with
A below N while ∀n B(n) is false
falsification
confirmation
The channel that closes is refutation; the direction left open is confirmation
— a finite record therefore says nothing beyond the range it verified
channel that closes
channel that does not exist
Figure 1: The one-sided channel of Theorem 1. Falsification closes after finitely many steps and
needs no further hypothesis; confirmation is not a halting algorithm, so no finite record decides
the universal statement. The asymmetry is structural, not a matter of insufficient computing
power.
6

2.4
The applicability of the theorem to Riemann Hypothesis
verification
The conclusion of current zero verification is that P(3 × 1012) is true. By the theorem,
this only shows that there is no zero off the critical line within the verified height range,
and does not show that P(T) holds for T > 3 × 1012. This limitation is not a negation of
verification work. The interval arithmetic and zero-counting control involved in advancing
verification to height 3 × 1012 are substantial mathematical work, and the reliability of
their conclusions is not diminished by the theorem. What the theorem changes is only
the logical type of this conclusion: it is an instance of the one-sided channel at a concrete
height, not a two-sided decision of the truth value of the universal statement.
Two directions of misreading must be avoided simultaneously. The first direction is
to read the theorem as “finite verification is worthless”. This is wrong. The value of
finite verification lies in excluding counterexamples and testing algorithms: if P(T0) were
refuted, the Riemann Hypothesis would be refuted, and the certainty of this refutation is
two-sided. The value of positive instances lies in maintaining the survival of the conjecture
within the verified range and in ensuring that any future counterexample must appear
outside the verified height. The second direction is to read the theorem as “since it cannot
confirm, verification height is meaningless”. This is equally wrong. The significance of
verification height is not to shorten the distance to a proof, but to extend the range in
which counterexamples are excluded; this range itself is a definite, statable mathematical
fact.
The conclusion of the theorem holds for universal statements over any decidable
predicate and does not depend on any special structure of the zero configuration space.
Later chapters will discuss the topological properties of tail violation and the constructive
conditions of error closure; those discussions take the conclusions of this chapter as
their logical premise: the one-sidedness of finite verification has been closed off by the
theorem, and any argument attempting to derive a universal conclusion directly from
finite verification is cut off here. The work of later chapters is not to strengthen this
closure, but, on the premise of acknowledging it, to examine what additional delivery
verification can be converted into a conditional conclusion when accompanied by it.
2.5
Hierarchical distinction among verification, proof, and
conditional conclusions
Before leaving this chapter, the statements at three levels must be written clearly, lest the
theorem be misused to negate argument forms not under its jurisdiction.
The first level is the unconditional theorem: a statement not depending on any
unproved conjecture. The prime number theorem and the classical result ζ(1 + it)̸ = 0
belong to this class. Their truth values do not change with the truth or falsity of the
Riemann Hypothesis.
The second level is the conditional theorem: a statement of the form “if the Riemann
Hypothesis holds, then a certain conclusion holds”. The substantive implication structure
of a conditional theorem means: when the Riemann Hypothesis is false, the conditional
theorem is automatically true (false antecedent implies true). Hence the truth values of
conditional theorems do not vary with the truth or falsity of the Riemann Hypothesis,
and their number provides no inductive information about the truth value of the Riemann
Hypothesis. To treat the existence of a large number of conditional theorems as evidence
7

that the conjecture is true is to misread logical implication as inductive support.
The third level is finite verification: P(T0) holds for a concrete T0. By the theorem,
there is no logical channel between this level and the first level. What verification provides
is counterexample exclusion and algorithm testing, not a decision of the truth value of
the universal statement.
The distinction among these three levels does not mean that finite verification has no
mathematical significance, nor that conditional theorems have no mathematical value.
Its significance lies in writing the logical strength of each level’s statement accurately, so
that the referent of the phrase “tool inadequacy” is not blurred: when what a problem
lacks is not a higher verification height but a closable argument shape, continuing to raise
the verification height will not change the logical state of the problem. This judgement
appears in this chapter only as a corollary of the logical stratification; its constructive
content—what additional delivery can convert verification into a conditional conclusion,
and the boundary of this conversion—is treated in theorem form in later chapters.
2.6
The certainty and boundary of this chapter’s conclusions
What this chapter establishes as certainly holding is: for universal statements over
decidable predicates, finite positive instances do not constitute confirmation, and finite
counterexamples constitute falsification; this asymmetry can be rigorously characterised
by the semi-decidability theorem; and the zero verification conclusion of the Riemann
Hypothesis belongs, by this logic, to an instance of the one-sided channel.
What must be treated with caution is the scope of application of this conclusion. The
theorem deals with the logical status of universal statements within the standard framework
of decidability. It does not deal with the following questions: whether, when background
knowledge independent of the verification record is adjoined, finite verification may
constitute inductive support; whether, within a particular philosophical or methodological
framework, the word “evidence” may be used in a manner different from truth-value
decision; and whether, for mathematical statements not of universal form, the logical
status of finite verification differs. This chapter makes no assertion on these questions. The
conclusion of the theorem is strictly limited to: within classical logic and the framework
of decidability, there is no deductive channel from P(T0) to ∀T P(T).
The clarification of this boundary is not a weakness of this chapter but the source of its
testability. If the constructive discussions of later chapters attempt to cross this boundary,
they must specify what additional delivery is adjoined; if they adjoin no additional delivery
and claim to have derived a universal conclusion from verification, then they already
contradict the theorem and require no further discussion.
Appendix: Description of key algorithms
(machine-checkable form of the semi-decidability
argument of theorem (ii))
The following describes the algorithmic structure of the two semi-decidable processes in
the proof of theorem (ii), for machine-check reproduction of the argument chain; it does
not constitute a new proof of the theorem itself.
Algorithm A (semi-decidable enumeration of the falsity set): the input is the encoding of
the universal statement P ≡∀n A(n). Execute the decision procedure for A(n) successively
8

for n = 0, 1, 2, . . . . If some decision returns “false”, halt and output “P is false”. If P is
false, the algorithm must halt within finitely many steps (because falsity means there
exists some n making A(n) false, and the enumeration will eventually reach that n). If P
is true, the algorithm does not halt. This algorithm semi-decides the falsity set of P.
Algorithm B (semi-decidable enumeration of the truth set, under the assumption that
M exists): if the algorithm M assumed in theorem (ii) exists, then for true P, M halts
and outputs “true”; for false P, M halts and outputs “false”. Algorithm B runs M directly
and thus obtains a semi-decision procedure for the truth set.
Derivation of the contradiction: by algorithm A, the falsity set is semi-decidable; by
algorithm B (under the condition that M exists), the truth set is semi-decidable. The
conjunction of the two gives the decidability of the truth set. But the standard encoding
of the halting problem gives that the truth set of statements of the form ∀n A(n) is
undecidable. Hence M does not exist.
In a machine-check implementation, the encoding of the undecidability of the halting
problem may take the standard form: take A(n) to be the negation of “program Px does
not halt at step n on input x”, then ∀n A(n) is equivalent to “Px does not halt on x”, whose
truth set is the complement of the halting problem and is undecidable. The details of
this encoding belong to the standard content of computability theory; only the structural
position is marked here and not expanded.
3
The Littlewood Counterexample: A Refuted
Intuition and the Chain of Explicit Upper Bounds
The function of this chapter is to place a logical fact into the empirical context of
a concrete number-theoretic problem. Chapter 2 has already established that finite
verification constitutes only a one-sided channel for a universal statement: a single
counterexample suffices for falsification, while arbitrarily many positive instances do not
constitute confirmation. This conclusion does not depend on any concrete mathematical
object, and its proof is self-contained. The Littlewood counterexample and the subsequent
work on explicit upper bounds discussed in this chapter do not aim to reinforce the logical
conclusion of Chapter 2; their function is to display the scale and form in which that
logical conclusion appears within a real number-theoretic problem. In other words, the
statements of this chapter belong to the level of empirical demonstration; their logical
force is zero, and their empirical force derives from the inaccessibility of the numerical
scales involved.
3.1
The Exact Form of the Refuted Universal Statement
Consider the prime-counting function π(x) and the logarithmic integral li(x). Within the
computable range, π(x) < li(x) has long held, and this numerical fact has led many to
regard “π(x) < li(x) for all x” as a reliable law. What must first be stated precisely is:
which universal statement is it that Littlewood’s theorem actually refutes?
The refuted statement is: for all x, π(x) < li(x). Littlewood proved in 1914 that
π(x) −li(x) changes sign infinitely many times as x tends to infinity. The fact that the
sign changes infinitely many times directly implies: there is no X such that for all x > X,
π(x) < li(x) holds; and likewise there is no X such that for all x > X, π(x) > li(x) holds.
9

Therefore, the universal statement “π(x) < li(x) for all x” is refuted, and its negation
appears in the form of infinitely many sign changes.
One easily overlooked misreading must be avoided here: Littlewood’s theorem does
not assert that the sign changes occur only in the limiting sense of “at infinity.” The
locations at which the sign changes occur are finite real numbers; it is only that these
locations are extremely large, beyond the reach of any direct numerical computation. The
non-constructive character of the theorem lies in this: it proves that the sign changes
infinitely many times, but it does not give the location of the first sign change, nor any
concrete sign-change point. Existence is given by reductio ad absurdum or by analytic
argument, not by construction. This non-constructiveness is precisely the starting point
of Skewes’s subsequent work: to convert “existence” into “existence below some statable
upper bound.”
Another level that must be distinguished is this: Littlewood’s theorem answers the
necessity of a change of sign, not the ranking of approximation quality. The fact that the
difference between π(x) and li(x) repeatedly changes sign at infinity does not directly imply
that “li(x) is not a good approximation” or that “the difference between π(x) and li(x) is
large in some average sense.” The sign-change theorem answers only the sign pattern, not
the precise order or average behaviour of the error term. To read the sign-change theorem
as a negation of the approximation quality of li(x) is an inference that exceeds the actual
content of the theorem.
Theorem 3.1 (Empirical content of Littlewood’s sign-change theorem). PROVED. π(x)−
li(x) changes sign infinitely many times as x tends to infinity. Therefore, the universal
statement “π(x) < li(x) for all x” is false, and its negation is realised in the form of
infinitely many sign changes.
Preserved meaning: an inequality that has long held within the computable range can
be systematically refuted farther out, and the refutation occurs infinitely many times.
Easily misread as: Littlewood’s theorem gives the location of the first sign change, or
refutes the practical value of li(x) as an approximating function.
3.2
From Existence to Upper Bound: Skewes’s Work
Littlewood’s proof is non-constructive: it establishes the existence of sign-change points,
but provides no computable upper bound. In mathematical practice, the gap between
an existence statement and a statable upper bound is substantial. Skewes’s two works of
1933 and 1955 gave such an upper bound under different hypotheses.
Skewes’s 1933 result gives, under the hypothesis that the Riemann hypothesis holds:
there exists x < exp(exp(exp(79))) such that π(x) > li(x). The form of this upper bound
is a triple exponential. In 1955, Skewes gave another upper bound without assuming the
Riemann hypothesis: there exists x < exp(exp(exp(7.705))) such that π(x) > li(x). This
upper bound is likewise of triple exponential form. Both upper bounds are upper bounds;
their statement content is “the first sign change occurs no later than this number,” not
“the first sign change is exactly this number” or “this number is the precise location of a
sign-change point.”
The numerical scale of the two upper bounds exceeds any possibility of intuitive
grasp. For a number of triple exponential form, even when the innermost exponent
is a moderate value such as 7.705, the number of decimal digits after expansion far
exceeds the order of magnitude of any countable object in the observable universe.
10

This scale is itself methodologically significant: it shows that “a counterexample exists”
and “a counterexample can be directly computed and located” can be separated by an
insurmountable gulf. The range that finite verification can cover and the range in which the
upper bound indicates a counterexample may lie are, in order of magnitude, at completely
different levels.
Theorem 3.2 (Form of the Skewes upper bound). PROVED. Under the hypothesis that
the Riemann hypothesis holds, there exists x < exp(exp(exp(79))) such that π(x) > li(x).
Without assuming the Riemann hypothesis, there exists x < exp(exp(exp(7.705))) such
that π(x) > li(x). Both upper bounds are of triple exponential form.
Preserved meaning: the existence of a sign-change point can be compressed into a
statable finite upper bound, but the numerical scale of that upper bound precludes any
possibility of direct computational location.
Easily misread as: the Skewes upper bound indicates the actual location of the first
sign change, or the triple exponential upper bound was already the best result obtainable
under the technical conditions of the time.
3.3
The Bays–Hudson Upper Bound and the Continuation of the
Upper-Bound Chain
After Skewes, the upper bound was progressively compressed. The technical basis of
this compression process includes large-scale computation of the zeros of the Riemann
ζ function and fine control of the error term in the explicit formula. In 2000, Bays and
Hudson gave a markedly improved upper bound: there exists x < 1.39822 × 10316 such
that π(x) > li(x). Their work also proved that in the vicinity of 1.39822 × 10316 there are
at least 10153 integers x satisfying π(x) > li(x), thereby strengthening “there exists at least
one sign-change point” into “there exists an interval densely populated with sign-change
points.”
The statement of this upper bound requires precision: it says that the first sign change
occurs within a range not exceeding 1.39822 × 10316, not that this number itself is a
sign-change point. The Bays–Hudson work was one of the best explicit upper bounds for a
long period after Skewes; the magnitude of its improvement came from increased precision
in zero computation and optimisation of the error-term estimate, not from some method
different in principle. The shape of the upper-bound chain is: each generation of work
pushes the statable upper bound forward, but the magnitude of the advance is limited by
the zero-computation capacity and the explicit-formula control technique of the time.
From the logical standpoint of Chapter 2, the significance of this upper-bound chain
does not lie in its “approaching” the true location of the sign-change point. The true
location of the sign-change point may be far smaller than the current upper bound, or may
be of the same order of magnitude as the upper bound; the advance of the upper-bound
chain does not change the logical type “upper bound.” Its significance lies in this: it
converts a purely existential statement into an exclusion range that finite verification can
reach. If future computation can verify, below the current upper bound, that π(x) < li(x)
holds for all x, then the upper bound is refuted; if computation cannot reach that height,
the upper bound retains its status as “the range of possible sign changes not yet excluded.”
This structure is precisely an instance, within a concrete number-theoretic problem, of the
one-sided channel described in Chapter 2: the upper bound is a one-sided statement that
11

can be refuted by a counterexample, not a determination of the location of the sign-change
point.
Theorem 3.3 (Bays–Hudson upper bound). PROVED. There exists x < 1.39822 × 10316
such that π(x) > li(x); and in the vicinity of 1.39822 × 10316 there are at least 10153
integers x satisfying π(x) > li(x).
Preserved meaning: the first sign change is compressed into a statable finite range,
and the existence of sign-change points within that range is dense rather than isolated.
Easily misread as: 1.39822 × 10316 is the location of the first sign change, or this upper
bound is already close to the true value of the sign-change point.
3.4
The Empirical Function and Logical Boundary of the
Counterexample
The Littlewood counterexample and the upper-bound chain discussed in this chapter
occupy a precise position within the logical framework established in Chapter 2: they
are neither logical premises of the conclusions of Chapter 2 nor reinforcements thereof.
The one-sided channel theorem of Chapter 2 has already self-sufficiently established the
conclusion that finite positive instances do not constitute confirmation; the function of
the Littlewood counterexample is to exclude a particular escape route.
The form of this escape route is: “violation, though logically possible, will not actually
occur.” Chapter 2 has already explained that finite positive instances do not logically
exclude violation outside the range; but someone may argue that the violation of certain
universal statements requires extreme conditions, and that the actual world (or the
actual mathematical object) will not satisfy these conditions. The empirical force of the
Littlewood counterexample lies in this: it displays an inequality that agrees completely
with intuition over an enormous range, yet necessarily fails farther out, and the location of
the failure exceeds the reach of any direct computation. This is not an imagined possibility
but a proved mathematical fact. Therefore, when confronted with the finite results of
zero verification, the escape route “violation will not occur outside the range” loses its
empirical credibility in the face of a Littlewood-type structure.
But empirical function and logical function must be strictly distinguished.
The
Littlewood counterexample does not prove that “finite verification cannot confirm a
universal statement”—Chapter 2 has already proved this independently. Nor does the
Littlewood counterexample provide any evidence concerning the truth value of the Riemann
hypothesis: between the sign-change behaviour of π(x) −li(x) and whether all zeros of
the ζ function lie on the critical line, there is no known logical implication. To read the
Littlewood counterexample as an inductive argument that “the Riemann hypothesis may
also fail far out” is to misread a structural analogy as logical inference. What this chapter
asserts is merely: the empirical form of the Littlewood counterexample makes the defence
“violation will not occur outside the range” psychologically and practically untenable, but
it does not change the logical conclusion already established in Chapter 2.
Theorem 3.4 (Functional positioning of the Littlewood counterexample). PROVED.
The empirical function of the Littlewood counterexample and the chain of explicit upper
bounds lies in excluding the escape route “violation will not actually occur”; its logical
function is zero, it does not constitute a reinforcement of the conclusions of Chapter 2,
and it provides no evidence concerning the truth value of the Riemann hypothesis.
12

Preserved meaning: the use of the counterexample is empirical demonstration, not
logical derivation; it deprives a particular defence of credibility, but does not change any
logical relation.
Easily misread as: the Littlewood counterexample supports the inductive inference
that “the Riemann hypothesis may be false,” or the structure of this counterexample can
be analogised to the structure of the Riemann hypothesis itself.
3.5
Methodological Comparison Between the Upper-Bound
Chain and Verification Height
By comparing the Littlewood upper-bound chain with zero verification, the value and
limits of verification height can be located more precisely.
In the Littlewood problem, the advance of the upper-bound chain depends on two
factors: the precision of ζ-function zero computation and the technique for controlling the
error term in the explicit formula. The compression of the upper bound is not achieved
by “searching harder for sign-change points”—directly searching for sign-change points at
the height of 1.39822 × 10316 is impossible in the foreseeable future. The compression of
the upper bound is achieved by improving theoretical tools: more precise zero counting,
tighter error bounds, more effective truncation strategies. This structure has reference
significance for understanding the limits of zero verification: an increase in verification
height does not itself produce a proof, just as the effort of searching for sign-change points
does not itself produce a tighter upper bound. What produces progress is the refinement
of theoretical tools.
But this comparison must not be pushed too far. In the Littlewood problem, each
compression of the upper-bound chain is a definite mathematical advance: the new upper
bound is strictly smaller than the old, and this strict inequality is provable. In the case
of the Riemann hypothesis, “an increase in verification height” does not constitute any
strict measure of “distance to proof.” There is no known function such that a statable
monotone relation exists between the verification height T and “the difficulty remaining
to be proved.” Therefore, the advance of the upper-bound chain and the advance of
verification height are not completely isomorphic in methodological status: the former has
a clear comparison baseline (the magnitude of the upper-bound value), the latter does not.
This asymmetry must be maintained when discussing “the value of verification height.”
The conclusion of this chapter is limited to the following: the Littlewood counterex-
ample displays a structure—an inequality that agrees with intuition over an enormous
range can systematically fail farther out, and the location of the failure exceeds any direct
computation. This structure causes the defence “violation will not occur outside the range”
to lose empirical credibility when confronted with finite verification results. But this
empirical demonstration does not change the logical conclusion of Chapter 2, nor does it
provide any inference concerning the truth value of the Riemann hypothesis. Subsequent
chapters will, on the premise of acknowledging this boundary, discuss the topological
properties of tail violation and the constructive conditions of the error closure.
13

4
Topological Genericity of Tail Violations: The Exact
Position of the Littlewood Counterexample
The task of this chapter is to convert the logical conclusion of Chapter 2 into a structural
reading, and to delineate precisely the boundaries within which this reading applies.
Chapter 2 has established that finite verification constitutes only a one-sided channel
for universal statements. The general observation that “finite samples cannot prove a
universal statement” is logical common knowledge, and its persuasive force is limited,
because one may reasonably retreat to the position that violations of certain propositions
require extreme conditions and do not occur in practice. This chapter supplies a structural
reading stronger than pure logic: in an appropriate configuration space, the occurrence
of a tail violation is not a pathological corner but topologically generic behavior. At the
same time, this chapter must state the applicability of this reading to the specific object
of the Riemann Hypothesis in conditional form, rather than as an unconditional claim.
We first set up the general framework of configuration spaces, then state the genericity
theorem, then give the bridging condition and the boundaries of interpretation, and finally
explain the logical independence between the reading of this chapter and the subsequent
error closure argument.
4.1
Configuration spaces and record structures
A genericity statement requires a topological space carrying “records”. Let X be a complete
metric space whose elements are called configuration objects. Each object X carries a
behavior record, whose form depends on the specific problem: for zero distribution
problems, the record may be the sequence of positions of the imaginary and real parts of
the zeros; for sign pattern problems, the record may be the signs of the difference function
on each interval. The record structure must satisfy two basic properties, which constitute
the entirety of the premises of Theorem 2; neither can be omitted.
The first is the local finiteness of the record: for any height T, the part of the record
relating to “height at most T” is the intersection of finitely many closed conditions, and
hence defines a closed set in X. For the zero position space, the number of zeros below
height T is controlled by the zero-counting function, and their positions form finite-
dimensional or countably many closed constraints; for the sign pattern space, the signs on
an interval are determined by finitely many inequalities. This property guarantees that
the set of all objects with “no violation below T” is closed in X.
The second is the stability of the low segment: for any object X in X and any small
neighborhood U, there exist some higher height T1 and an object X′ in U such that
X′ agrees with X on the record below T, while a violation can be implanted in the
interval (T, T1). For spaces carried by analytic objects, this property is realized by small
perturbations: when the perturbation is sufficiently small, the low-segment record remains
unchanged while the high-segment record can be altered. For discrete record spaces, this
property is realized by local adjustments on finitely many degrees of freedom.
Under these two properties, define FT as the set of all objects with “no violation below
height T”. By the local finiteness of the record, FT is closed in X. For T1 < T2 one has
FT2 ⊂FT1; this nesting relation comes from “no violation below T2” implying “no violation
below T1”. For any fixed T0, FT0 is itself a complete metric space (as a closed subset of
X), and the subspace topology on it is induced by the metric of X.
14

4.2
The genericity theorem for tail violations
Theorem 4.1 (Genericity of tail violations). Let X be a complete metric space satisfying
the two record properties described in 4.1, and let FT be the closed set of objects with “no
violation below height T”. Then for any fixed T0, the set
WT0 = {X ∈FT0 : X exhibits a violation somewhere above T0}
is open and dense in the subspace FT0. Equivalently, the never-violating set ET0 = FT0 \WT0
is a meager set in FT0.
Preserved meaning: within any verification state of “no violation below T0”, configura-
tions exhibiting a tail violation are topologically dense, and never-violating configurations
contain no nonempty open set.
Easily misread as: a randomly chosen configuration has a high probability of violating,
or violations constitute a majority in the frequency sense.
Proof. We first show that WT0 is open in FT0. Take X ∈WT0; then there exists some
height T1 > T0 such that X exhibits a violation in the interval (T0, T1). By the local
finiteness of the record, “exhibiting a violation in (T0, T1)” is a conjunction of finitely many
open conditions (the violation occurs within a bounded height interval, and each specific
violation event is determined by finitely many inequalities), hence it is an open set in FT0.
The set X belongs to this open set, so WT0 is open.
Next we show that WT0 is dense in FT0. Take any object X in FT0 and any small
neighborhood U (in the subspace topology of FT0). By the stability of the low segment,
there exist a higher height T1 > T0 and an object X′ in U such that X′ agrees with X on
the record below T0, while a violation is implanted in the interval (T0, T1). Then X′ ∈FT0
(because the low-segment record is unchanged), and X′ ∈WT0 (because a violation has
occurred), and X′ ∈U. Hence U ∩WT0 is nonempty. By the arbitrariness of X and U,
WT0 is dense in FT0.
Finally we show that ET0 is a meager set. WT0 is open and dense; its complement
ET0 = FT0 \ WT0 is closed and contains no nonempty open set (for if ET0 contained a
nonempty open set V , then V ∩WT0 = ∅, contradicting the density of WT0). A closed set
with empty interior is a meager set. This completes the proof.
Here the wording of the final step of the proof must be stated precisely, so as not to be
confused with the standard form of the Baire theorem. The standard form of the Baire
theorem states: in a complete metric space, the intersection of countably many dense
open sets is still dense. The conclusion of Theorem 2 can be derived from this form, but
the derivation must be made clear. For each positive integer k, let Tk = T0 + k and define
Wk = {X ∈FT0 : X exhibits a violation in (T0, Tk)}.
Each Wk is open and dense in FT0 (openness from local finiteness, density from stability
of the low segment). Their union S
k Wk = WT0 is an open set; since each Wk is dense,
the union is also dense (a union of dense sets contains any one of them, hence is dense).
Therefore WT0 is open and dense, and its complement ET0 is a meager set. This derivation
uses only the elementary fact that “the union of countably many open dense sets is open
and dense”, and does not directly invoke the intersection form of the Baire theorem; the
role of the Baire theorem here is to guarantee that nonempty open sets of the complete
15

metric space FT0 are not covered by countably many meager sets, but the conclusion of
Theorem 2 itself does not require this guarantee. Stating the conclusion as “the violation
set is the union of countably many open dense sets, hence open and dense; its complement
— the never-violating objects — is a meager set” yields a cleaner logical chain.
4.3
The exact meaning of genericity: topology, not probability
The conclusion of Theorem 2 must be strictly distinguished from probability statements.
Genericity provides no frequency or probability information; it only says that in every
nonempty open neighborhood one can find a violating object, while never-violating objects
contain no nonempty open set. This distinction is not a technical detail; it is the core of
the interpretive boundary of Theorem 2.
Specifically, Theorem 2 does not assert that “a configuration randomly chosen subject
to no violation below T0 violates in the tail with high probability”. Such an assertion
requires a measure on X to be specified, and no measure is specified in the statement
of Theorem 2. Different measures can give entirely different probability values: under
some measures, the probability of the violation set can be arbitrarily close to zero; under
others, arbitrarily close to one. What Theorem 2 guarantees is only topological density, a
property that does not vary with the choice of measure, but it also implies nothing about
the behavior of a “typical object” in the measure-theoretic sense.
The practical implication of this distinction is: what Theorem 2 excludes is the
possibility that “never-violating objects form an open set”. If someone claims that “a
violation, although logically possible, does not occur in the actual configuration space”,
then for this claim to be expressed topologically, it is necessary that the never-violating
objects contain some nonempty open set — that is, there exists a neighborhood in which all
objects never violate. Theorem 2 shows that no such open set exists. But Theorem 2 does
not exclude the logical possibility that “never-violating objects have probability one under
some specific measure”; excluding this possibility requires additional measure-theoretic
arguments, which this chapter does not provide, and it does not claim that Theorem 2
implies them.
Proposition 4.2 (The topological content of genericity). The genericity in Theorem 2
is a topological statement, not a probability statement: it asserts that the violation set is
open and dense in FT0 and that the never-violating set is meager; it asserts no frequency
or probability under any measure.
Preserved meaning: genericity excludes the topological retreat of “never-violating
objects contain a nonempty open set”; it does not concern typicality in the measure-
theoretic sense.
Easily misread as: genericity means that violations occur “almost surely” in the random
sense, or that never-violating objects are negligible in probability.
4.4
The bridging condition: the relation between the space of
Theorem 2 and the configuration space of ζ zeros
Theorem 2 is a theorem about abstract complete metric spaces satisfying the two record
properties of 4.1. Its conclusion holds for any such space, independently of whether
the elements of the space correspond to some concrete number-theoretic object. When
16

Theorem 2 is applied to the specific problem of the Riemann Hypothesis, an additional
bridging condition is needed, linking the abstract space X to the actual zero configuration
space of the ζ function. This bridging condition is not part of the proof of Theorem 2,
nor can it be derived from Theorem 2; it is an independent condition requiring separate
argument. This section writes this condition in explicit form and delineates the effect of
its holding or failing on the reading of Theorem 2.
Bridging condition (B). [PROGRAMMATIC] There exists a complete metric space
X satisfying the two record properties of 4.1, and satisfying:
(B1) the actual zero configuration of the ζ function (or its record below height T) belongs
to X;
(B2) the construction of “implanting a violation” in X is realizable on a nonempty subset of
the ζ zero configuration space, and the resulting object still satisfies the zero-counting
bound N(T) = O(T log T) and low-segment record consistency.
Preserved meaning: the topological reading of Theorem 2 applies to the ζ function
if and only if there exists a space carrying both the actual zero configuration and the
implanted-violation configurations, and the implantation operation preserves the basic
constraints of zero counting.
Easily misread as: the bridging condition is already implicit in the proof of Theorem 2,
or the ζ zero configuration space automatically satisfies the two properties of 4.1.
Each clause of the bridging condition (B) requires separate examination. Concerning
(B1), the record of the actual zero configuration of the ζ function below height T is given
by the positions of the imaginary and real parts of the zeros; the zero count is controlled
by the explicit form of the Riemann–von Mangoldt formula, and the positions are subject
to the analytic constraints of the functional equation and the explicit formula. Placing
these records into a complete metric space is feasible: one simply takes an appropriate
completion of the zero position sequence. But the proof of the statement “the actual
zero configuration belongs to X” depends on prior control of the zero distribution, and
this control is itself a substantive result of analytic number theory, which no topological
construction can supply.
Concerning (B2), this is the most substantive part of the bridging condition. The
operation “move a zero whose imaginary part lies in (T0, T1) off the critical line” is a
local perturbation in the pure zero position space; but if one requires that the perturbed
object still correspond to some legitimate ζ function or L-function, the problem becomes
entirely different. The zero positions of the ζ function are not independently adjustable:
they are subject to the strong constraints of the explicit formula, the functional equation,
and the zero-counting function. Moving one zero off the critical line while preserving
the zero-counting bound and the low-segment record can be realized in the sense of
“discrete point sets”; but for that point set to correspond to the zero configuration of some
L-function, known existence results for families of L-functions are required, and this is
itself an independent number-theoretic problem that cannot be obtained automatically
from a topological construction.
Therefore, whether the bridging condition (B) holds is a problem of two different
strengths at the level of “discrete point sets” and at the level of “L-function configurations”.
At the discrete point set level, taking X to be the completion of the space of “discrete
point sets satisfying N(T) = O(T log T) whose low-segment record agrees with that of ζ”,
17

both (B1) and (B2) can be realized at the level of construction: implanting a violation
preserves the zero-counting bound and the low-segment record, which follows directly
from the stability of the low segment in 4.1. At the level of L-function configurations,
the validity of (B2) requires additional number-theoretic input, and this chapter does not
claim that the bridging at this level has been established.
This distinction has a direct effect on the interpretation of Theorem 2. Theorem 2 holds
in the discrete point set level X, and its conclusion is: in the configuration space of objects
with “no violation below T0 and satisfying the zero-counting bound”, tail violations are
generic. This reading has a limited but nonempty significance for the Riemann Hypothesis:
it shows that from the verification state “no violation below T0” alone, together with
the basic constraints of zero counting, one cannot exclude the topological density of tail
violations. But it does not say whether the actual zero configuration of the ζ function is
“typical” in this space, nor does it say what the topological distance is between the actual
zero configuration and the implanted-violation configurations. If the space of actual zero
configurations is “sparse” in X, then the genericity reading of Theorem 2 may not transfer
to the actual zero configuration. This possibility is a boundary that this chapter must
state explicitly, not a technical detail that can be omitted.
Proposition 4.3 (The boundary of the bridging condition). The applicability of Theorem 2
to the ζ function depends on the bridging condition (B). At the discrete point set level,
(B) can be realized at the level of construction; at the level of L-function configurations,
the validity of (B) is an independent number-theoretic problem, and this chapter does not
claim it has been solved.
Preserved meaning: the topological reading of Theorem 2 holds at the discrete point set
level; its transfer at the level of L-function configurations is an open structural problem.
Easily misread as: Theorem 2 has already proved the genericity of tail violations in the
actual zero configuration of the ζ function, or the bridging condition (B) is a corollary of
the proof of Theorem 2.
4.5
The exact position of the Littlewood counterexample
After the boundary delineation of 4.4, the position of the Littlewood counterexample
within the framework of this chapter can be stated accurately.
Chapter 3 has explained: the Littlewood theorem proves that π(x) −li(x) changes
sign infinitely many times, thereby refuting the universal statement “π(x) < li(x) holds
for all x”, and the locations of sign changes are finite but extremely large. Theorem 2 of
this chapter, in contrast, gives a general topological reading: in any configuration space
satisfying the record properties, tail violations are generic. The relation between the two
must be stated precisely.
The Littlewood counterexample is not a logical premise of Theorem 2. The proof
of Theorem 2 uses only the two record properties of 4.1 and does not depend on any
concrete number-theoretic counterexample. Even if the Littlewood theorem did not exist,
Theorem 2 would still hold as an abstract topological statement. Conversely, Theorem 2
is not a corollary of the Littlewood theorem either; Theorem 2 concerns the topological
structure of configuration spaces, while the Littlewood theorem concerns the sign pattern
of the difference of a specific function, and the two operate at different levels of argument.
The empirical function of the Littlewood counterexample lies in excluding a specific
retreat. This retreat takes the form “a violation, although logically possible, does not
18

actually occur”. Theorem 2 shows at the topological level that this retreat fails in the
configuration space — never-violating objects contain no nonempty open set. But the
topological statement of Theorem 2 is abstract, and the reader may still ask: does this
abstract genericity have an actual counterpart in real number-theoretic problems? The
Littlewood counterexample answers this question: it exhibits an inequality that agrees with
intuition over an enormous range, necessarily fails further out, and whose failure location
lies beyond any direct computation. This is not a hypothetical topological possibility but
a proved number-theoretic fact. Therefore, when the genericity reading of Theorem 2 is
applied to zero verification, the defense “no violation will occur beyond the verified range”
loses empirical credibility in the face of a Littlewood-type structure.
But this empirical function must be strictly distinguished from a logical function. The
Littlewood counterexample does not prove Theorem 2 — Theorem 2 is self-contained.
Nor does the Littlewood counterexample strengthen the one-sided channel theorem of
Chapter 2 — Chapter 2 is self-contained. The function of the Littlewood counterexample
is: to establish an empirical correspondence between the topological structure identified
by Theorem 2 and real number-theoretic problems, so that the abstract reading of
“genericity” is not read as a topological repackaging of pure logical common knowledge.
This correspondence is an empirical demonstration, not a logical derivation; its force comes
from the numerical scale being beyond direct reach, not from any deductive relation.
Proposition 4.4 (The functional placement of the Littlewood counterexample). The
Littlewood counterexample is an extreme empirical manifestation of the topological structure
identified by Theorem 2; it constitutes neither a logical premise of Theorem 2 nor a
strengthening of the one-sided channel theorem of Chapter 2.
Preserved meaning: the empirical function of the Littlewood counterexample is to
exclude the retreat of “a violation does not actually occur”; its logical function is zero.
Easily misread as: the Littlewood counterexample proves the genericity of tail vio-
lations, or the conclusion of Theorem 2 depends on the existence of a Littlewood-type
counterexample.
4.6
Logical independence from the error closure argument
Theorem 2 of this chapter and the error closure theorems of subsequent chapters belong
to two independent levels of argument, and this independence must be written down
before leaving this chapter, lest the genericity reading be misread as a premise of the error
closure argument.
Theorem 2 concerns the topological properties of configuration spaces: within the
verification state “no violation below T0”, tail violations are generic. The direction of this
statement is “verification state ⇒topological structure”; it involves no error bound of any
arithmetic function, nor the conversion of zero information into arithmetic information.
The error closure theorem concerns the opposite direction: under the zero-information
hypothesis “all zeros with |γ| ≤T lie on the critical line”, the error bound of ψ(x) can be
controlled explicitly. The direction of this statement is “zero information ⇒arithmetic
information”; it does not depend on the genericity of Theorem 2, nor on whether the
bridging condition (B) holds at the level of L-function configurations. The extrapolation
of the error closure is conditional: it derives arithmetic conclusions from zero information,
not all zero information from finite zero information.
19

The independence of the two directions means: whether the bridging condition (B) of
Theorem 2 holds does not affect the validity of the error closure theorem; and whether
the constants of the error closure theorem are explicitly computable does not affect
the topological conclusion of Theorem 2. Chapter 2 has already explained that error
bounds can amplify the local content of verification into conditional arithmetic conclusions,
but cannot turn a one-sided channel into a two-sided channel. This chapter adds: the
genericity reading of Theorem 2 also does not participate in this amplification process. Its
function is to exclude the retreat of “a violation does not actually occur”, not to supply
an extrapolation premise for the error closure.
Proposition 4.5 (The independence of the two levels of argument). The genericity
reading of Theorem 2 and the error closure theorem belong to the two independent directions
“verification state ⇒topological structure” and “zero information ⇒arithmetic information”;
the former is not a premise of the latter, and the validity of the latter does not depend on
the bridging condition of the former.
Preserved meaning: the genericity reading and the error closure argument are logically
independent of each other; the holding conditions and applicable boundaries of each can
be assessed separately.
Easily misread as: the genericity of Theorem 2 is a preparatory step for the error
closure theorem, or the validity of the error closure theorem strengthens the applicability
of Theorem 2 to the ζ function.
4.7
The certainty and the boundaries of the conclusions of this
chapter
What this chapter establishes with certainty is: in a complete metric space satisfying the
local finiteness and low-segment stability of the record, tail violations are open and dense
in the subspace of objects with “no violation below T0”, and the never-violating set is
meager; the proof of this conclusion uses only the two record properties and depends on no
concrete number-theoretic object. Genericity is a topological statement, not a probability
statement; it excludes the topological retreat that “never-violating objects contain a
nonempty open set”, and provides no frequency information in the measure-theoretic
sense.
What requires prudent treatment is the applicability of the conclusion of this chapter
to the Riemann Hypothesis. The transfer of Theorem 2 to the ζ function depends on the
bridging condition (B); at the discrete point set level, (B) can be realized at the level of
construction, and the reading of Theorem 2 holds at this level; at the level of L-function
configurations, the validity of (B) is an independent number-theoretic problem, and this
chapter does not claim it has been solved. If the space of actual zero configurations
is sparse in the space of Theorem 2, then the genericity reading may not transfer to
the actual zero configuration; this possibility is a boundary explicitly delineated by this
chapter, not a technical detail that can be omitted.
This chapter does not claim that Theorem 2 strengthens the logical conclusion of
Chapter 2, nor does it claim that Theorem 2 supplies a premise for the subsequent error
closure argument. The function of Theorem 2 is, while accepting the one-sided channel
conclusion of Chapter 2, to give a structural reading stronger than pure logic, and to state
the applicability of this reading to concrete number-theoretic objects in conditional form.
20

This explicitness of the conditional form is the source of testability of this chapter: any
argument claiming that Theorem 2 applies directly to the actual zero configuration of the
ζ function must first prove that the bridging condition (B) holds at the corresponding
level; if it cannot, then that argument exceeds the boundary delineated by this chapter.
5
Error Closure: What Additional Delivery Upgrades
Verification into a Conclusion
The tail violation genericity theorem established in Section 4 has as its domain of discourse
an abstract configuration space, whose objects are constrained only by the finiteness
of the record condition. The actual zero configurations of the ζ function are subject
to multiple analytic constraints—the explicit formula, the zero-counting function, the
functional equation—and form a subset of the former space; whether this subset has
nonempty interior in the former space is an open problem. The central claim of this
section is: the error closure, as the channel for upgrading verification, does not depend on
the resolution of the above bridging condition; the extrapolation direction of Theorem 3
is “zero information ⇒arithmetic information,” whose premise is a hypothetical assertion
about the location of zeros at finite height, not the universal verification state handled by
the genericity theorem of Section 4. The two levels are logically independent.
5.1
The truncated explicit formula theorem
Let ψ(x) = P
pk≤x log p be Chebyshev’s second function, and denote the nontrivial zeros
by ρ = β + iγ.
Theorem 5.1 (Theorem 3 (truncated explicit formula theorem)). Let T satisfy 2 ≤T ≤x,
and suppose that all nontrivial zeros of ζ with |γ| ≤T lie on the critical line β = 1/2.
Then
ψ(x) = x + O
 √x log2 T

+ O
x log2(xT)
T

,
where the implied constants are absolutely computable.
Preserved meaning: assuming the critical line up to finite height T, one obtains an
explicit error bound on the arithmetic function ψ(x), whose main term is x and whose
two error terms come respectively from the sum over the retained zeros and from the
contribution of the truncated tail.
Easily misread as: the theorem “proves that the Riemann hypothesis at finite height
implies strong error control on the distribution of primes,” thereby constituting support
for the conjecture. In fact, Theorem 3 is only a conditional implication: the antecedent is
assumed, the consequent is concluded, and the theorem itself makes no assertion about
the truth of the antecedent.
Proof sketch. Start from the Riemann–von Mangoldt explicit formula for ψ(x): for
non-integer x > 1,
ψ(x) = x −
X
ρ
xρ
ρ −log(2π) −1
2 log(1 −x−2),
with the zero series summed symmetrically in increasing order of |γ|. Truncate the
series at |γ| = T. The control of the truncation error relies on two classical facts: the
21

zero-counting function bound N(T) = O(T log T), and the partial reciprocal-zero estimate
P
|γ|≤T 1/|ρ| = O(log2 T) derived from it by Abel summation. Under the critical-line
hypothesis, each retained zero satisfies |xρ| = √x, so the retained terms contribute
O(√x log2 T) in total. The contribution of the truncated tail is given by Abel summation
together with the bound for N(T) as O
 x log2(xT)/T

. Adding the two terms yields the
conclusion.
Taking T = √x (for large x, which satisfies 2 ≤T ≤x), the first term is O(√x log2 x)
and the second is O
 √x log2(x3/2)

= O(√x log2 x), giving ψ(x) = x + O(√x log2 x). The
precise location of this order of magnitude requires that the comparison baseline be written
out clearly. The classical error bound for ψ under the Riemann hypothesis is itself of
order O(√x log2 x): the explicit form |ψ(x) −x| < √x(log x)2/(8π) given by Schoenfeld
1976 (under the Riemann hypothesis, for sufficiently large x) is of exactly this order.
The original theorem of von Koch 1901 is stated in the form π(x) = Li(x) + O(√x log x).
The single logarithmic factor separating the ψ-form and the π-form comes from the
elementary conversion between the Chebyshev function and the prime-counting function:
from ψ(x) = x + O(√x log2 x), partial summation gives π(x) = Li(x) + O(√x log x), in
which one factor of log2 x is cancelled by the denominator log x. Hence the order achieved
by the truncation estimate at T = √x is of the same order as the classical bound in the
ψ-form, with no loss of order; the margin of the truncation method lies on two levels.
The first is the level of constants: the implied constants are derived directly from the
first-order counting bound N(T) = O(T log T), without second-order refinement, leaving
room for optimization. The second is the level of the choice of T: deviating from √x
does not change the main-term order, but only redistributes the two error terms and their
constant factors. If a comparison with von Koch’s original π-form bound is desired, it
should be carried out through the standard conversion above, and the comparison baseline
is registered as π(x) = Li(x) + O(√x log x).
Preserved meaning: with T = √x, the error term is O(√x log2 x), of the same order as
the classical von Koch bound for ψ under the Riemann hypothesis; the π-form statement
O(√x log x) is obtained by elementary conversion, and the difference of one logarithmic
factor between the two forms does not constitute a cost of the truncation method.
Easily misread as: the theorem “recovers” von Koch’s exact error term, or its error
bound is “inferior to” von Koch’s original result. The truncation estimate delivers the
classical order in the ψ-form; the comparison with the original π-form theorem must pass
through the elementary conversion, and the conversion difference is not a loss.
5.2
The error closure criterion
The substantial contribution of Theorem 3 lies not in the order of the error term itself,
but in that it exhibits in explicit form “under what conditions finite verification can be
converted into a conditional conclusion.” Formalizing this observation yields the criterion:
Proposition 5.2 (Criterion (the four conditions for error closure)). For a finite verification
to be upgraded to a conditional conclusion, the following must hold simultaneously:
1. Stability of statement. The error bound attached to the verification must be writable
as an explicit function E(T) of the verification parameter T, rather than merely
asserting “there exists some error.”
2. Recomputability. The constants and functional form in this error bound must be
22

reproducible step by step from known results independent of the proposition to be
proved; black-box estimates are not permitted.
3. Legality of the extrapolation direction. The inference step from “zeros with |γ| ≤T
lie on the critical line” to the error bound on arithmetic functions must not use, in
reverse, the channel “finite zero information ⇒all zero information” that was sealed
in Sections 2 and 4. The extrapolation direction of Theorem 3 is zero information
⇒arithmetic information, and this direction is legal; the reverse direction does not
hold.
4. Explicitness of the spatial inclusion. Between the configuration space covered by the
verification and the configuration space of zeros on which the extrapolation depends,
an explicit inclusion or approximation relation must be stated. Concretely for the ζ
function: the interval-arithmetic verification of Platt–Trudgian covers the location
of zeros up to height 3 × 1012, and this coverage relation is direct, depending on no
topological assumption about a “space of verification states.”
Preserved meaning: the error closure criterion converts the question “can the verification
be upgraded” into four conditions that can be checked one by one; the fourth condition
excludes the possibility of misusing the genericity of an abstract configuration space as a
conclusion about a concrete problem.
Easily misread as: satisfying the four conditions “proves” the Riemann hypothesis.
Precisely the opposite: when the four conditions are satisfied, what is obtained is a
conditional conclusion: if the antecedent holds, the consequent holds. The truth of the
antecedent itself still requires independent determination.
Remark 5.3 (Remark (level independence of the criterion from the genericity theorem)).
The four criteria above do not depend on any conclusion of the tail violation genericity
theorem of Section 4. The function of the genericity theorem is to exclude the retreat
of “logically possible but in practice non-occurring violations”; it neither participates in
nor needs to participate in the extrapolation of Theorem 3. The extrapolation premise of
Theorem 3 is the hypothetical assertion “zeros within T lie on the critical line,” not the
structural reading “in some topological space, violations are generic.” The two levels can
be separated completely in logic: even if the bridging problem of the genericity theorem
can never be resolved, Theorem 3 still stands as a conditional implication; conversely,
even if the error bound of Theorem 3 is improved to optimality, the scope of applicability
of the genericity theorem is not thereby extended. Conflating the two is a category error.
Preserved meaning: Theorem 3 and the genericity theorem serve different argumenta-
tive purposes—the former constructs a channel, the latter excludes retreats—and neither
can replace the other.
Easily misread as: the genericity theorem provides some kind of “topological support”
for Theorem 3. It provides no support whatsoever; the self-sufficiency of Theorem 3 does
not rest on any topological reading.
23

1. Stability of statement. The
bound is an explicit function
E(T), not “there exists some error”
2. Recomputability. Constants
and functional form rebuilt from
results independent of the claim
3. Legality of direction.
Zero information to arithmetic
information, never the converse
4. Spatial inclusion. The coverage
of the verified range is stated as
an inclusion or an approximation
Theorem 3.
ψ(x) = x+O(√x log2 x),
PROVED in
conditional form
If any one condition
fails, the record
stays evidence and
not conclusion
failure
condition to be checked
what is gained
what is not
Figure 2: The four conditions of error closure (Proposition 5.1). Each condition is checked on
its own; only their conjunction upgrades a finite verification into a conditional conclusion about
arithmetic functions, and the upgrade never turns the one-sided channel into a two-sided one.
5.3
Boundaries and limits
The effectiveness of the error closure channel is constrained by three hard boundaries, each
arising from the logical form of Theorem 3 itself rather than from external limitations.
Boundary 1: one-sidedness is irreversible. The antecedent of Theorem 3 is “all zeros
with |γ| ≤T lie on the critical line.” If this antecedent is false, Theorem 3 gives no
information about the error in ψ(x). The error bound can amplify the local content of
finite verification into a conditional arithmetic conclusion, but cannot turn one-sided
verification into a two-sided decision. A single counterexample suffices to refute the
antecedent, and arbitrarily many values of T satisfying the antecedent do not constitute a
confirmation of “all T.” This is the direct manifestation, at the level of construction, of
the asymmetry characterized in Theorem 1, and it is not altered by the explicitness of the
error bound.
Boundary 2: the choice T = √x is constrained by the precision of the truncation
method. Taking T = √x is the most natural balance point, making the two error terms of
the same order. But this choice does not mean that T can be arbitrarily large: the condition
of Theorem 3 requires T ≤x, and as T approaches x, the second term O
 x log2(xT)/T

approaches O(log2(x2)) = O(log2 x), while the first term becomes O(√x log2 x), and the
two terms are no longer balanced. The error bound of Theorem 3 attains its optimal √x
order at T = √x; deviating from this point does not improve the order of the main error,
but only changes its constant factor.
Boundary 3: the absence of a numerically evaluated constant does not constitute a
logical gap. Theorem 3 asserts that the implied constants are absolutely computable,
but this section does not give their numerical values. This omission does not affect the
validity of the theorem as a conditional implication: criterion (1) requires “stability of
statement” rather than “a concrete numerical value already stated,” and criterion (2)
requires “recomputability” rather than “already recomputed.” The classical work of Rosser
and Schoenfeld provides a complete framework for the recomputation of explicit estimates
of prime functions, and subsequent interval-arithmetic verification inherits this tradition
24

at the technical level. Numerically evaluating the constant is engineering construction, not
logical reinforcement; not completing this construction does not weaken the argumentative
structure of Theorem 3.
Remark 5.4 (Remark (the precise referent of “tool inadequacy” at the level of error closure)).
If “tool inadequacy” is located at the level of error closure, its precise meaning is: current
theory has not produced a closable error argument shape from finite zero information
to a universal conclusion, rather than that computational power is insufficient to push
T higher. Theorem 3 exhibits one local sample of a closable error argument: given the
antecedent, the error bound is recomputable. What is missing is the universalization path
of the antecedent itself; this path lies not within the truncation techniques of the explicit
formula, but in the uniformization of zero exclusion estimates, the control of remainder
terms of short-interval explicit formulas, and the transfer of statistical hypotheses for
families of L-functions to individual conjectures. None of these three gaps can be replaced
by “computing more.”
Preserved meaning: the limit of error closure is that it can convert hypotheses into
conclusions, but cannot generate the hypotheses themselves; tool inadequacy refers to
the absence of the hypothesis-generation mechanism, not to a deficiency of verification
computing power.
Easily misread as: raising the verification height or improving the constant in the error
bound can “approximate” a proof. The direction of approximation is wrong: increasing
the verification height does not change the logical nature of the one-sided channel, and
improving the error bound does not change the assumed status of the antecedent.
Appendix (key algorithm description, replacing code
implementation)
The verification flow of the error closure criterion can be abstracted into the following
steps, independent of any specific software library:
Step A: independent recomputation of the zero-counting upper bound. For a given T,
use the main term of the Riemann–von Mangoldt formula N(T) ≈(T/2π) log(T/2π) −
T/2π + 7/8 together with remainder control to compute an upper bound for the number
of zeros with |γ| ≤T. The remainder must be controlled using published explicit bounds
(e.g., Rosser–Schoenfeld-type estimates), and no unproved assumptions may be introduced.
Step B: separation of the two terms of the truncation error. Estimate the retained-
term contribution as √x · P
|γ|≤T 1/|ρ|, where the bound on the sum is derived by partial
summation from the counting upper bound of Step A. Estimate the tail contribution
as the explicit upper bound x ·
R ∞
T (log t/t2) dt, which can be computed directly. The
constants of both terms come from the constants of the counting upper bound used in
Step A.
Step C: balance point check. For a given range of x, compute the T that makes the
two error terms of the same order (approximately √x), and verify that T satisfies the
condition 2 ≤T ∗≤x of Theorem 3. If T ∗falls outside the condition, Theorem 3 does not
apply to that x.
Step D: registration of the antecedent state. Register “whether all zeros with |γ| ≤T
lie on the critical line” as a hypothetical antecedent, with source annotation “conditional
hypothesis, not a verified fact.” This registration is not upgraded to a proved fact by
the existence of numerical verification within T; the relation between the height of the
numerical verification and T ∗must be stated explicitly and must not be conflated.
25

Step E: extrapolation-direction check. Confirm that in the inference path from the
antecedent of Step D to the error bound of Step B, there is no hidden step of “finite-height
information ⇒all zero information.” If such a step exists, the extrapolation does not
satisfy criterion (3) and must not be used as a conditional conclusion.
6
Three Classes of Statements and the Exact Location
of Tool Inadequacy
In public discussion of the Riemann Hypothesis and in part of the specialist literature
there persists a categorical confusion: the number or verification height of conditional
theorems is treated as incremental support for the truth value of the conjecture. Sections
2 and 4 have already closed off this inferential path at the logical and the topological
levels respectively; Section 5 demonstrated the independent validity of the error closure
as a channel for generating conditional conclusions. On this basis the present section
completes three tasks: first, it strictly separates the statements that actually exist into
three classes and argues that no strength-convertible relation holds among them; second,
it clarifies that the reason conditional theorems do not constitute inductive support lies
not in “if the conjecture were false, conditional theorems would not hold in large numbers”
but in the truth-value structure of material implication itself, which renders the number
of conditional theorems informationally inert with respect to the truth of the antecedent;
third, it locates “tool inadequacy” as a missing argument shape and explicitly lists the
concrete constitution of that lack—which includes one boundary condition arising from
the argument structure itself.
6.1
The strict separation of three classes of statements
Definition 6.1 (Classification of statements). [Proved] With respect to the Riemann
Hypothesis and its related objects, the mathematical statements that actually exist fall,
by logical strength, into three classes:
The first class, unconditional theorems. Their truth value does not depend on any
unproved hypothesis. The prime number theorem (π(x) ∼x/ log x) and ζ(1 + it)̸ = 0 for
every real t belong to this class. The proof chain of an unconditional theorem is closed:
the premise of each inference step is either a proved theorem or an unfolding of definitions,
and no suspended hypothesis node exists.
The second class, conditional theorems. Their form is “if the Riemann Hypothesis holds,
then Q”, where Q is some arithmetic or analytic conclusion. The original theorem proved
by von Koch in 1901 under the Riemann Hypothesis is carried by the prime-counting
function in the form π(x) = Li(x)+O(√x·log x). The corresponding classical bound for the
Chebyshev second function ψ under the Riemann Hypothesis is ψ(x) = x + O(√x · log2 x);
the explicit form |ψ(x)−x| < √x(log x)2/(8π) (for sufficiently large x) given by Schoenfeld
in 1976 is of this order, and the logarithmic factor separating the ψ-form from the π-form
is borne by the elementary conversion between the two function forms, not by the cost of
truncation methods (for calibration see Section 7.2 of Chapter 7). The error bound of the
truncated explicit formula characterised by Theorem 3 of Section 5 likewise belongs to
the conditional theorems: its antecedent is “the zeros with |γ| ≤T lie on the critical line”,
not “the Riemann Hypothesis holds”; this antecedent is automatically satisfied for every
T when the Riemann Hypothesis holds, so Theorem 3 under the Riemann Hypothesis
26

delivers precisely the classical order of the ψ-form, and elementary conversion returns it
to von Koch’s original π-form conclusion with no loss of order. In the proof chain of a
conditional theorem the antecedent is an explicitly marked suspended node; that node is
not proved, only assumed.
The third class, finite verification. Its form is “for some concrete parameter range, the
instances of some universal statement have been checked one by one and no counterexample
has been found”. The interval-arithmetic verification of Platt–Trudgian, covering heights
up to 3 × 1012, constitutes the currently strongest instance of this class of statement. The
truth value of a finite verification is determinate: it is an assertion about a finite set
and is in principle decidable by finite computation. But its logical strength is strictly
weaker than that of the first two classes: it neither implies an unconditional theorem nor
constitutes the antecedent of a conditional theorem.
Proposition 6.2 (Non-interchangeability of the three classes of statements). [Proved]
None of the following inferential relations holds among the three classes of statements
above: (i) from finite verification to a conditional theorem; (ii) from a conditional theorem
to an unconditional theorem; (iii) from the number of conditional theorems to the truth
value of the antecedent.
Proof. (i) A conditional theorem requires a proof of the inferential relation between
antecedent and consequent, whereas finite verification supplies only instances of the
antecedent within a finite range. The inference from “P(T0) holds” to “if P(T) then Q”
requires the construction of a deductive chain from P to Q, and that chain cannot be
generated by enumeration of instances. Theorem 1 of Section 2 has already closed off
this channel from the standpoint of decidability. (ii) A conditional theorem takes its
antecedent as hypothesis; from “if P then Q” together with “finite instances of P” one
cannot infer that P is true, still less that Q holds unconditionally. (iii) See 6.2.
Preserved meaning: The three classes of statements differ in logical type and cannot
be substituted for or converted into one another; a conditional theorem is not a “weakened
theorem”, and a finite verification is not a “partial conditional theorem”.
Easily misread as: An accumulation of conditional theorems, or an increase in the
height of finite verification, can in some “limiting” sense approximate an unconditional
theorem. No such limiting process exists; the difference of logical type is not a matter of
quantity.
6.2
Conditional theorems do not constitute inductive support: a
structural analysis of material implication
A common defence runs as follows: a large number of conditional theorems have been
proved, which at least shows that the Riemann Hypothesis is a “fruitful” hypothesis and
thereby raises the credibility of its being true. This defence confuses the truth value of
conditional theorems with the epistemological status of their antecedent.
Proposition 6.3 (The number of conditional theorems carries no information about
the truth value of the antecedent). [Proved] Let P be the Riemann Hypothesis and
let Qi (i ∈I) be the consequents of a family of conditional theorems, with statement
form P ⇒Qi. Then the truth value of Qi—under the standard semantics of material
implication—does not vary with the truth or falsity of P: when P is false, P ⇒Qi is
automatically true, irrespective of the truth value of Qi itself. Hence there is no functional
27

dependence between the cardinality |I| of the set {P ⇒Qi : i ∈I} and the truth value of
P.
Proof. Truth table of material implication: P ⇒Q is true whenever P is false. Thus for
every i, the truth value of P ⇒Qi when P is false is true, independently of Qi. Therefore,
whether P is true or false, the truth value of each element of {P ⇒Qi : i ∈I} may be
true; the size of |I| constitutes no discriminating information about the truth value of P.
Q.E.D.
Remark 6.4 (A common direction of erroneous argument). [Programmatic] A seemingly
plausible objection is: “if P were false, so many important Qi would not have been proved
as consequences of P; therefore when P is false these conditional theorems ‘would not
hold so naturally’.” This objection fails under the logic of material implication: when
P is false, the truth value of P ⇒Qi does not depend on whether Qi is “important” or
“natural”, but only on the fact that P is false. To make the number of conditional theorems
into inductive evidence one would need to introduce a non-classical conditional logic or
a causal theory of “which conditional theorems the mathematical community chooses to
prove”; neither lies within the inferential framework of standard mathematical practice.
Hence treating the number of conditional theorems as support for P is, under standard
logic, a category error.
Preserved meaning: There is no logical channel between the number of conditional
theorems and the truth value of the Riemann Hypothesis; the richness of conditional
theorems reflects the heuristic power of the conjecture as an organising hypothesis, not
the probability of its truth.
Easily misread as: The richness of conditional theorems “disproves” the Riemann
Hypothesis—this is equally untenable: when P is true, P ⇒Qi is likewise true. The
richness is entirely neutral as to the truth or falsity of P.
6.3
What “tool inadequacy” precisely refers to: the constitution
of the structural gap
Definition 6.5 (Current inventory of the structural gap). [Programmatic] If “tool
inadequacy” is located as “current theory has not yet supplied a closable argument shape
leading from finite verification to a universal conclusion”, then the lack is constituted by
the following four items. The first three are technical gaps internal to number theory; the
fourth is a boundary condition of the argument structure.
Item one: uniformisation of zero-repulsion estimates. Current estimates of the pro-
portion of zeros on the critical line (such as Conrey’s 2/5 result and its subsequent
improvements) lack a consistent framework with the quantitative control of zero repulsion.
To control, at full height, the possibility of zeros deviating from the critical line, one needs
a uniform version of the repulsion estimate as T →∞, not merely pointwise estimates for
fixed T.
Item two: control of the remainder of the explicit formula on short intervals. The error
term O(x · log2(xT)/T) of Theorem 3 of Section 5 gives O(√x · log2 x) at T = √x, which
is control on long intervals (of length ∼x). To convert zero information into conclusions
about the distribution of primes on short intervals (of length ∼x1/2+ε), one needs stronger
consistency of the explicit-formula remainder on short intervals; this involves estimates of
oscillatory cancellation in the sum over zeros, and no explicit form of the same grade as
Theorem 3 is currently available.
28

Item three: transfer of statistical hypotheses on families of L-functions to individual
conjectures.
Random matrix theory gives precise predictions for the zero statistics
of families of L-functions, but these predictions concern family averages. To deduce
deterministic conclusions about a single L-function (the ζ-function being its simplest
member) from family-average behaviour requires some “de-averaging” mechanism; this
mechanism does not presently exist, and its absence is not a matter of computational
precision but a manifestation of a structural problem.
Item four: the bridging condition between the configuration space of verification states
and the actual configuration space of zeros. The tail-violation genericity theorem of
Section 4 holds in a complete metric space subject to the finiteness constraint of the
recording condition. That space contains objects after arbitrary perturbation, whereas
the zero configuration of the ζ-function is subject to multiple constraints from the explicit
formula, the zero-counting function and the functional equation. Whether the “implanted
violation” objects constructed by the genericity theorem—for example, moving some
zero off the critical line—still belong to some nonempty open subset of the legitimate
configurations of the ζ-function has not been proved. If the actual zero configuration
space is too sparse within the configuration space of Theorem 2, then the applicability of
the genericity reading to the ζ-function is confined to the empirical function of “ruling out
escape routes”, and the transitivity of its structural reading is not established.
Remark 6.6 (The type difference between the fourth item and the first three). [Proved]
The first three items are technical gaps internal to number theory: their filling belongs to
the category of “computing more correctly”—new analytic tools or estimation techniques
are required, but no re-examination of the argument structure is involved. The fourth
item is different: it requires no new number-theoretic theorem, but a clarification of
the logical relation between the topological reading of Section 4 and the constructive
channel of Section 5. Criterion (iv) requires that “the containment or approximation
relation be stated”; in the case of the ζ-function what has been directly stated is the
containment relation: the verification of Platt–Trudgian covers the positions of the zeros
of the ζ-function themselves within a given height, not some representative element in
an abstract space. The approximation metric between the verification state space and
the hypothesis antecedent space has not been registered; this omission does not affect the
validity of the conditional implication of Theorem 3, but constitutes an unfinished item at
the level of registration (Section 7.4 of Chapter 7 gives a graded registration). Hence the
validity of Theorem 3 does not depend on the resolution of the fourth item. What the
suspension of the fourth item affects is the scope of applicability of the genericity reading
of Section 4, not the logical force of the error-closure channel of Section 5. The fourth
item is listed alongside the first three in order to make the inventory of “tool inadequacy”
complete at the level of argument structure, not to suggest that they enjoy the same
epistemological status.
Preserved meaning: “Tool inadequacy” comprises two levels: technical lacks internal
to number theory, and boundary conditions of the argument structure itself; the former
require new mathematics, the latter require logical clarification, and neither can be
replaced by an increase in computational resources.
Easily misread as: The existence of the fourth item weakens the rigour of any theorem
in Section 4 or Section 5. It weakens no proved proposition; it marks the applicable
boundary of cross-sectional inference.
Proposition 6.7 (Independence of computational power from argument shape). [Pro-
29

grammatic] Let C be the available computational resources, H the verification height, and
S the closedness of the argument shape. Then ∂S/∂C = 0: an increase in computational
resources does not change the closed state of the argument shape. Littlewood-type results
together with the genericity theorem of Section 4 show that even if H is pushed to any
finite height, the inference step from “P(H) holds” to “∀T P(T)” is not generated. The
closing of an argument shape requires a new deductive structure, not more enumeration of
instances.
Preserved meaning: Computational resources and argument closedness lie in different
dimensions; translating “tool inadequacy” as “insufficient computing power” is categorically
mistaken.
Easily misread as: Computational resources have no value in mathematical research.
Quite the contrary: the legitimate value of finite verification lies in excluding counterex-
amples and testing algorithms, and these two functions are not devalued by the logical
character of the one-sided channel; they merely do not shorten the distance to a universal
proof.
Appendix (the inspection procedure for the inventory of
structural gaps, in place of a code implementation)
For any advance claimed to be “close to a proof”, the following steps check which of the
three classes of statements it falls into, and which one or several of the four items above
the filled gap belongs to:
Step A: determination of statement type. Check whether the final assertion of the
advance contains an unproved hypothesis as antecedent. If it does, mark it as a conditional
theorem; if it asserts only the result of instance checks within a finite range, mark it
as finite verification; if no suspended node exists in the proof chain, mark it as an
unconditional theorem. The three labels are mutually exclusive, and no mixed label of
“partially unconditional” is permitted.
Step B: check of inductive support. If the advance is claimed as “support” for the
Riemann Hypothesis, check whether its support mechanism depends on the number of
conditional theorems or on the height of finite verification. If so, mark it as a category
confusion: the truth value of a conditional theorem is neutral as to the truth or falsity of
the antecedent, and the height of finite verification does not generate a universal conclusion.
If the support mechanism depends on some other structure (for example, the discovery of
a new zero-repulsion mechanism), proceed to Step C.
Step C: classification of the gap. Map the structural claim identified in Step B onto the
four gaps: (i) if the claim concerns control of the distribution of zeros near the critical line,
assign it to item one; (ii) if it concerns the error of arithmetic functions on short intervals,
assign it to item two; (iii) if it concerns statistical inference for families of L-functions,
assign it to item three; (iv) if it concerns the applicability of the genericity reading of
Section 4, assign it to item four. A single advance may touch several gaps at once, but
the status of each gap must be registered independently.
Step D: special handling of the fourth item. If the advance concerns the application
of the genericity theorem to the ζ-function, an additional check is required: whether the
constructed violation object (or perpetual absence of a violation object) can be realised
in some nonempty open set of legitimate configurations of the ζ-function. If this check is
30

not completed, the genericity reading possesses only the empirical function declared in
Section 4 (ruling out the escape route that “the violation will not actually occur”) and
may not be cited as a structural conclusion about the zero configuration of the ζ-function.
This restriction does not extend retroactively to the conditional conclusion of Theorem 3
of Section 5.
7
Assertion Audit: Comparison Baselines, Premise
Attribution, and Internal Checking of Registration
Strength
This paper sets four criteria for “verification upgraded to conclusion”: statable, recom-
putable, directionally legitimate, and explicitly spatial (the criterion of Section 5.2). A
set of criteria that applies only to external verification without referring back to itself is
incompletely executed: this paper itself contains quantitative assertions, and wherever
two quantities are compared a comparison baseline must be registered; wherever a premise
is invoked in a proof its premise attribution must be registered; wherever an external
estimate is cited its citation strength and domain of validity must be registered; wherever
registration is made under a conditional framework its strength tier must be registered;
and wherever the same object is asserted in several places, the counting consistency of
those assertions must also be registered. This chapter executes an audit of all quantitative
assertions and paired statements of this paper according to these five items. The audit
does not alter the truth value of any proved proposition; what it alters is the assertional
precision of certain statements, and its results are registered in the style of falsification and
correction records in 7.5. The audit conclusion comes first: among all audit objects, the
literature-attribution class, the estimation class, and the counting-consistency check are
correct; one comparison assertion’s comparison baseline, after calibration, is stated more
strongly rather than more weakly (7.2); the premise attribution of two proof passages
and the registration strength of one citation have been corrected (7.3, 7.4). All proved
propositions of Chapters 2, 4, 5, and 6 are unaffected by this chapter.
7.1
Audit Checklist and Decision Criteria
Registration (list of audit objects)
[PROVED] This paper has nine quantitative assertions in total: (i) N(3 × 1012) ≈
1.3 × 1013 (principal-term estimate of zero counting, tagged [MEASURED]); (ii) Skewes’
1933 upper bound x < exp(exp(exp(79))); (iii) Skewes’ 1955 unconditional upper bound
x < exp(exp(exp(7.705))); (iv) the Bays–Hudson upper bound 1.39822 × 10316 and
the neighboring 10153 sign-change integers; (v) the error order ψ(x) = x + O(√x log2 x)
delivered by Theorem 3 at T = √x; (vi) the zero-counting upper bound N(T) = O(T log T)
and the zero-sum estimate Σ|γ|≤T1/|ρ| = (1/2π) log2 T +O(log T); (vii) the classical upper
bound of the form |ζ′/ζ(σ + it)| ≪log2 t; (viii) the lower bound ≥2/5 for the proportion
of zeros on the critical line (Conrey) and the attribution statement of its subsequent
improvements (first item of Section 6.3); (ix) the order-of-magnitude comparison in Section
3.2 between the triple-exponential scale and the count upper bound of the observable
universe (an estimative statement). The decision criteria are given before the decisions:
(ii)(iii)(iv)(vi)(vii)(viii) are literature-attribution assertions, and the criterion is agreement
with the statements of the original literature; (i)(ix) are estimative assertions, and the
31

criterion is order-of-magnitude self-consistency with the estimative identity marked; (v)
is a comparison assertion, and the criterion is that the comparison baseline is correctly
registered and that the two compared quantities belong to the same functional form. There
is in addition one counting-consistency check object: the statements in the introduction
and in Section 5.2 concerning the number of conditions of the error-closure criterion (see
the registration at the end of 7.4).
Preserved meaning: The audit objects are completely listed, the decision criterion of
each item is given before the decision, and the audit itself becomes a recomputable object.
Easily misread as: The listing itself constitutes a recomputation of the assertions; the
listing is only the input of the audit, and the recomputation is executed in 7.2–7.4.
Registration (the audit’s access path and domain of influence)
[PROVED] The audit of this chapter executes, for all nine assertions, the same three-
step procedure as criterion (ii): listing (this registration), independent recomputation
(7.2–7.4), and registration check (7.5). All nine assertions are instance-level assertions
at the statement layer; defects found in the audit are uniformly graded as “registration
defects”, and their correction touches no proof chain of any theorem—the proof structures
of Theorem 1, Theorem 2, and Theorem 3 are not changed by the calibration of assertional
formulations. This delimitation of the domain of influence is consistent with the discipline
of two-level independence in Section 4.6: the validity of construction-layer conclusions
does not depend on the assertional state of the statement layer, just as the validity of
Theorem 3 does not depend on the bridging state of Theorem 2.
Preserved meaning: The scope, method, and domain of influence of the audit are
explicitly delimited: the audit may retract statements, but cannot touch proofs.
Easily misread as: The listing of the audit is itself a new theorem; the listing and
registration are the execution of criteria (i) and (ii) on this paper itself and produce no
new mathematical content.
Check results (summary)
[PROVED] (i) The principal term (T/2π) log(T/2π)−T/2π+7/8 at T = 3×1012 takes
the value about 1.28 × 1013, and after including the −T/2π correction about 1.24 × 1013,
which is self-consistent with “about 1.3 × 1013”, and the original text already bears the
[MEASURED] tag, so the registration is correct. (ii)(iii)(iv) The numerical values agree
with the public literature records. (vi) The derivation is given in Appendices E and F,
where the leading coefficient (1/2π) log2 T of the zero sum comes from the logarithmic-
square term of
R
(1/2π)(log(t/2π)−1)/t dt, and the check is correct. (viii) The attribution
agrees with the public literature: Conrey proved in 1989 that at least 2/5 of the nontrivial
zeros lie on the critical line, and the formulation “the 2/5 result and its subsequent
improvements” matches the state of the literature, so the registration is correct. (ix):
estimating layer by layer in log10, the intermediate layer exp(exp(79)) of exp(exp(exp(79)))
is about 101033.9, and the number of decimal digits after expansion is of the order 101033.9,
far exceeding the number of atoms in the observable universe (about 1080), so the order
of magnitude holds and the registration is correct. (vii) The registration strength needs
correction, see 7.4. (v) The comparison baseline needs calibration, see 7.2.
7.2
Comparison Baseline Calibration: Two Forms of the von
Koch Error Term
The early formulation of comparison assertion (v) was: “The truncated estimate differs
from von Koch’s original result by one logarithmic factor, the source being the coarseness
32

of the estimate of the truncated tail.” The object of this calibration entry is not the
mathematical content of Theorem 3, but the registration of the comparison baseline of
that sentence. The complete calibrated comparison is given below.
The original theorem proved by von Koch in 1901 under the Riemann hypothesis is
carried by the prime-counting function form:
π(x) = Li(x) + O(√x · log x),
and this form is equivalent to the Riemann hypothesis. The corresponding classical bound
for the Chebyshev second function ψ under the Riemann hypothesis is:
ψ(x) = x + O(√x · log2 x),
and the explicit form |ψ(x) −x| < √x(log x)2/(8π) (for sufficiently large x) given by
Schoenfeld in 1976 is of this order. The order difference between the two forms is one
logarithmic factor, whose source is the elementary conversion between the Chebyshev
function and the prime-counting function. Let θ(x) = Σp≤x log p. From ψ(x) = θ(x) +
θ(x1/2) + θ(x1/3) + · · · and the Chebyshev estimate θ(x1/k) = O(x1/k), with the number
of terms not exceeding log x/ log 2, one obtains θ(x) = ψ(x) + O(√x log x). Further, by
Abel summation, π(x) = θ(x)/ log x +
R x
2 θ(t)/(t log2 t) dt + O(1) and Li(x) = x/ log x +
R x
2 dt/ log2 t + O(1); subtracting the two gives π(x) −Li(x) = (θ(x) −x)/ log x +
R x
2 (θ(t) −
t)/(t log2 t) dt + O(1).
Substituting θ(x) −x = O(√x log2 x): the first term is O(√x log x); in the integral
term (θ(t) −t)/(t log2 t) = O(t−1/2), and the integral gives O(√x). In total π(x) =
Li(x)+O(√x log x). In the conversion one factor of log2 x is cancelled by the denominator
log x; this is the inherent order difference between the two function forms and is independent
of the truncation method.
Thus, the ψ(x) = x + O(√x log2 x) delivered by Theorem 3 at T = √x is of the same
order as the classical von Koch bound in the ψ form; the truncated estimate reaches
the classical order at T = √x, and there is no loss of order. The genuine margin of the
truncation method lies at the constant level (the implicit constant is derived directly from
the first-order upper bound N(T) = O(T log T), without second-order refinement) and at
the level of the choice of T (deviating from √x does not change the order of the principal
term, but only the allocation of the two error terms). When compared with von Koch’s
original π-form bound, the comparison baseline is registered as π(x) = Li(x)+O(√x log x),
which must be reached through the above conversion.
Proposition (accurate comparison between the truncated estimate and the classical
bound)
[PROVED] The ψ(x) = x + O(√x log2 x) delivered by Theorem 3 at T = √x is of
the same order as the classical von Koch bound for the ψ function under the Riemann
hypothesis; von Koch’s original theorem is stated as π(x) = Li(x) + O(√x log x), and the
difference of one logarithmic factor between the ψ form and the π form is borne by the
elementary conversion and does not constitute a loss of order of the truncation method.
The margin of the truncation method lies at the constant level and at the level of the
choice of T.
Preserved meaning: The comparison assertion, after calibration, is stated more strongly
rather than more weakly—the truncated estimate reaches the classical order, and the
early formulation “one logarithmic factor more than the original result, the source being
the coarseness of truncation” is retracted by calibration; what is retracted is the baseline
registration, not any mathematical content.
33

Easily misread as: The calibration claims that Theorem 3 recovers the exact form
of von Koch’s original theorem. What it claims is the equality of the ψ-form orders;
the π-form conclusion must be obtained through conversion, and the numericalization of
constants remains engineering construction as registered in Appendix C.
7.3
Premise Attribution Check: The Division of Labor Between
Two Record Properties in the Proof of Theorem 2
The proof of Theorem 2 (main text 4.2 and Appendix B.2) invokes the two record properties
of 4.1. The premise–conclusion attributions, checked item by item, are as follows.
Proposition (premise–conclusion attribution checklist)
[PROVED] The premise attributions of the conclusions in the proof of Theorem 2 are:
the closedness of the set FT of “no violation below height T”, and the description of a
specific violation within a fixed bounded interval as a conjunction of finitely many open
conditions (the input of openness)—the premise is the local finiteness of the record (first
item of 4.1); the existence of the implanting construction, that is, for any X ∈F(T0) and
any neighborhood U, there exist T1 > T0 and X′ ∈U such that X′ exhibits a violation
within (T0, T1) (the input of density)—the premise is the low-segment stability of the
record (second item of 4.1); the meagerness of the set of never-violating points—obtained
directly from the definition: V is an open dense set, its complement is closed and contains
no nonempty open set, and closed and nowhere dense is meager, without invoking any
form of Theorem D.1 of Appendix D.
Theorem D.1 (the Baire category theorem, that the intersection of countably many
dense open sets is still dense) functions in this paper only as background explanation:
F(T0), as a complete metric space, cannot be represented as a union of countably many
meager sets. The proof of this paper uses only the elementary fact that “the union
of dense open sets is still a dense open set”, consistent with the treatment in Section
4.2. In other words, what this paper uses is the dual image of Baire’s theorem rather
than its intersection form; wherever the proof of Theorem 2 is cited under the name of
“Baire’s theorem”, the accurate tier is this direct translation of the definition together with
elementary union operations.
Preserved meaning: The dependencies of the proof of Theorem 2 are registered item
by item, the premise of each step can be independently identified in 4.1, and each link of
the proof chain can be checked separately.
Easily misread as: The argument for meagerness requires the intersection form of
Baire’s theorem. It does not: the intersection form guarantees that the intersection of
countably many dense open sets is still dense, whereas this paper needs only the elementary
fact about “unions” and the definition of complement.
7.4
Calibration of Citation Strength, Registration Strength, and
Counting Consistency
Registration (citation tier of the ζ′/ζ upper bound)
[PROVED] The estimate |ζ′/ζ(σ +it)| ≪log2 t used in Appendix F.2 has the complete
form: it holds when σ ≥−1/2 and the distance of t from the ordinate of a zero is ≫1/ log t,
and its proof is found in the corresponding lemma of Chapter 3 of Titchmarsh (1986) (or the
corresponding result of Ingham (1932)), the derivation tools being N(t+1)−N(t) ≪log t
and Jensen’s formula. This paper cites it in the capacity of a classical result, omitting
34

the intermediate estimates of the contour shift; the positioning of Appendix F there is
a proof sketch rather than a fully formalized derivation. This registration satisfies the
recomputability of criterion (ii): the constants and the functional form can be recomputed
step by step from the cited literature, and it is not a black box.
Registration (tier of the constants c1, c2)
[PROGRAMMATIC] Appendix C gives the structure, source, and recomputation path
of c1, c2 (the counting upper bound of Appendix E is derived through the Abel summation
of Appendix F), and the digit-by-digit numerical values are engineering construction. The
status of this registration is unchanged: the criterion requires “statable, recomputable”
and does not require “specific numerical values already stated”.
Registration (registration strength of criterion (iv))
[PROVED] For the ζ function, the inclusion relation required by criterion (iv) has
been directly stated: the interval-arithmetic verification of Platt–Trudgian covers the zero
locations of the ζ function themselves up to height 3 × 1012, and the object of verification
and the antecedent of the extrapolation point to the same configuration (the zeros of
ζ), not to a representative element in some abstract space. The approximation metric
between the verification state space and the hypothesis antecedent space is not registered;
this omission does not affect the validity of the conditional implication of Theorem 3, but
constitutes an unfinished item at the registration level, and its explicit formulation is left
to subsequent construction. Accordingly, the accurate registration tier of “self-sufficiency
of the error-closure channel” is: the inclusion relation is stated, the approximation metric
is not registered.
Registration (counting consistency of the number of criteria)
[PROVED] The statements of the error-closure criterion in the third layer of the intro-
duction and in Section 5.2 have been aligned item by item: the introduction enumerates
item by item according to the four conditions of Section 5.2—statability, recomputabil-
ity, legitimacy of the extrapolation direction, and explicitness of the spatial inclusion
relation—and the two statements about the same object correspond one-to-one in number
and content. This consistency is itself executed according to the “statable” standard of
criterion (i): two statements of the same criterion within the same framework must not
exhibit counting drift.
Preserved meaning: The strength tiers of the four registrations are made explicit: the
reader can thereby judge which citations are directly recomputable, which are engineer-
ing to-do items, which registration items contain declared omissions, and whether the
statements of the same object in various places correspond item by item.
Easily misread as: The unregistered approximation metric weakens Theorem 3. It does
not weaken the logical force of the conditional implication; it only marks the boundary
of the registration item; reading “not registered” as “proved” is precisely the misuse that
criterion (iv) is meant to exclude.
7.5
Registration of Audit Results (Style of Falsification and
Correction Records)
Original conception: the error bound obtained by the truncated explicit formula at
T = √x has one logarithmic factor more than von Koch’s original result, and this
factor comes from the coarseness of the estimate of the truncated tail. Falsification
mode: comparison baseline mismatch. Von Koch’s original theorem of 1901 is carried
by π(x) = Li(x) + O(√x log x), whereas the classical bound for the ψ function under the
35

Riemann hypothesis is itself O(√x log2 x); the two compared quantities do not belong to
the same functional form, and the differing logarithmic factor is borne by the elementary
ψ/π conversion. The truncated estimate at T = √x exactly reaches the classical order
of the ψ form. Capitalization destination: the statement in the T = √x passage of
Section 5.1 is rewritten into the calibrated form; the proposition of 7.2 gives the complete
comparison; the corresponding sentence of Appendix C.1 is rewritten in sync; the relevant
formulations in the abstract, introduction, and conclusion layers are calibrated in sync.
What is retracted is the registration of the comparison baseline, not any mathematical
content of Theorem 3.
Original conception: Appendix B.2 uses “the finiteness of the record conditions” as the
basis for implanting the violation construction. Falsification mode: premise misattached.
The existence of the implanting construction is provided by the low-segment stability of
the record (second item of 4.1); the local finiteness of the record (first item) provides the
inputs of closedness and openness. Capitalization destination: the proof of Appendix
B.2 is rewritten as a three-step attribution registration, the checklist of 7.3 gives the
main-text-level version, and the premise of each step can be independently identified in
4.1.
Original conception: Appendix B.2 invokes Theorem D.1 to obtain “the set of never-
violating points is meager”. Falsification mode: citation too strong. That the complement
of an open dense set is a closed meager set is a direct translation of the definition and
requires no form of Baire’s theorem; the intersection form of D.1 is irrelevant to the proof
of this paper. Capitalization destination: the meagerness step of B.2 is changed to a direct
translation of the definition, and the sole function of D.1 in this paper is registered (the
background of non-meagerness of complete spaces, see 7.3).
Original conception: criterion (iv) “has made the self-sufficiency of the error-closure
channel explicit”. Falsification mode: registration strength too strong by half a tier.
Criterion (iv) requires that “the inclusion or approximation relation be stated”; what is
actually stated is the inclusion relation, and the approximation metric is not registered.
Capitalization destination: the corresponding formulations of the note in Section 6.3
and of the conclusion layer are downgraded to the accurate tier “the inclusion relation is
directly stated, the approximation metric is not registered” (7.4).
Original conception: the error-closure criterion is stated in the same form in the
introduction and in the main text. Falsification mode: counting drift. The introduction
once enumerated “there are three criteria”, whereas Section 5.2 has four conditions; the two
statements about the same object cannot correspond one-to-one, violating the applicability
of criterion (i) to this paper itself. Capitalization destination: the introduction is rewritten
into the form that enumerates item by item according to the four conditions of Section
5.2 (the counting-consistency registration of 7.4), and the two statements are aligned from
then on.
Original conception: Section 6.1 takes “ψ(x) = x + O(√x · log x)” as the carrying
form of von Koch’s 1901 result, and reads the degeneration of Theorem 3 under the
Riemann hypothesis as “one logarithmic factor more than the original result, as noted in
Section 5”. Falsification mode: second occurrence of comparison baseline mismatch. The
calibration of 7.2 has already established: von Koch’s original theorem of 1901 is carried
by π(x) = Li(x) + O(√x log x), the classical bound of the ψ form is itself O(√x log2 x),
and Theorem 3 at T = √x exactly reaches the classical order of the ψ form and returns
to the original π-form conclusion through elementary conversion. That passage of 6.1
places the order of the π form on the ψ form, and restates, as “one log factor more”, the
36

early formulation already retracted in 5.1, 7.2, Appendix C.1, and the conclusion layer;
moreover, the cross-reference “as noted in Section 5” dangles because Section 5 has been
rewritten. In addition, that passage is not among the nine items of the 7.1 checklist: the
checklist’s scope is “all quantitative assertions”, whereas comparative attribution assertions
(by which functional form a result is carried, and which order that form corresponds to)
are not covered by that scope, constituting a type gap in the audit coverage—the baseline
standard for comparison assertions within the same paper has already been established,
and attribution assertions are another entry point of the same type of risk. Capitalization
destination: the second-class conditional theorem passage of 6.1 is rewritten into the
calibrated form (carrying form and order stated separately); the 7.1 checklist accordingly
adds a class of audit objects: all comparative attribution assertions are subject to the
same baseline standard as comparison assertion (v), and this registration is the completed
form of that addition; reference [12] Schoenfeld 1976 is added so that the explicit form of
the classical ψ-form bound is verifiable; 8.5 adds half a sentence of registration in sync.
What is retracted is the attribution registration of the carrying form and the anchor of
the cross-reference, not any proved proposition.
8
Conclusion
This paper addresses the level confusion problem of whether “having been verified up
to a certain height constitutes approaching a proof”, and establishes three mutually
independent statements that do not impersonate one another, at the logical, topological,
and constructive layers. The independence of the three statements is the structural
guarantee of the reliability of the conclusions: the validity of any one does not depend on
the bridging status of the other two, and the domain of applicability of any one neither
expands nor contracts with the strength of the other two. All quantitative assertions of
this paper have been calibrated by the internal audit of Chapter 7 (comparison baseline,
premise attribution, citation and registration strength, counting consistency); the audit
does not change the truth value of any conclusion of this chapter, only the precision of
formulation of individual assertions. Below, the determinate conclusions are collected by
layer, each with its scope of validity and its open boundary marked.
8.1
The logical layer: irreversibility of the one-sided channel
Conclusion 1 (one-sidedness of finite verification).
PROVED Finite verification of a universal statement constitutes only a one-sided channel:
a single counterexample suffices to decide the statement false, and this decision can be
carried out reliably in finitely many steps; arbitrarily finitely many positive instances do
not constitute grounds for deciding it true. This asymmetry is characterized by the semi-
decidability theorem, whose hardness comes from the standard encoding of the halting
problem and does not depend on any specific mathematical object. Zero verification for
the Riemann Hypothesis has advanced to the height 3 × 1012, covering approximately
1.3 × 1013 zeros (this number is an estimate from N(T) = O(T log T), not an exact count);
its logical status is “P(3×1012) holds”, not any evidence for “P(T) holds for T > 3×1012”.
Preserved meaning: The truth-decision channel of finite verification is unidirectional;
the accumulation of positive instances does not change the direction of this channel.
37

Easily misread as: One-sidedness devalues verification work. It does not devalue it;
it only writes down precisely the logical status of verification. The legitimate value of
verification is located separately in Section 8 (constructive layer).
8.2
The topological layer: the boundary of applicability of
genericity of tail violations
Conclusion 2 (structural reading of tail violations and its qualification).
PROVED In a complete metric space satisfying the finiteness of the record condition,
for any verification state of “no counterexample found so far”, the configurations in which
a violation occurs in the tail segment form a dense open set in the subspace, and the
configurations with “no violation ever” form a meager set. This conclusion is a topological
statement, not a probabilistic one: it specifies no measure, but asserts that a violating
object can be found in every nonempty open neighborhood, and that the objects with
no violation ever contain no nonempty open set. Littlewood’s theorem on the repeated
sign change of π(x) −li(x) is the extreme empirical manifestation of this structure; its
function is to exclude the escape route “logically possible but will not actually occur”, not
to strengthen the logical conclusion.
An indispensable qualification must be marked here: this structural reading holds in a
configuration space satisfying the bridging condition. For the actual zero configurations
of the ζ function, whether the bridging condition holds—that is, whether the violating
objects constructed by the genericity theorem are reachable in some nonempty open
set of the legitimate configurations of the ζ function—is an open structural problem.
That moving the zeros off the critical line preserves the zero-counting upper bound and
the low-segment record can be guaranteed by construction in the abstract space, but is
unargued under the analytic constraints of the ζ function. Therefore, for the Riemann
Hypothesis as a concrete object, the applicability of Conclusion 2 is limited to its empirical
function (excluding escape routes); the transferability of its structural reading is not
established. This qualification does not weaken the strictness of Conclusion 2 in its own
statement space, but delimits the logical boundary of its transplantation to concrete
number-theoretic problems.
Preserved meaning: Genericity of tail violations holds strictly in the abstract configu-
ration space; its applicability to the ζ function is constrained by the bridging condition,
which has not been proved.
Easily misread as: The suspension of the bridging condition invalidates Conclusion 2.
It does not invalidate it; Conclusion 2 simply cannot be cited as a structural conclusion
about the zero configurations of the ζ function, and can only be cited as an empirical
demonstration of excluding escape routes.
8.3
The constructive layer: the error closure channel and its
limits
Conclusion 3 (error closure as the only known channel for upgrading verifica-
tion).
PROVED The truncated explicit formula theorem states: if all nontrivial zeros of ζ with
|γ| ≤T lie on the critical line, then ψ(x) = x + O(√x · log2 T) + O(x · log2(xT)/T), and
taking T = √x (for large x) gives ψ(x) = x + O(√x · log2 x). This order of magnitude
38

is the same as the classical von Koch bound for ψ under the Riemann Hypothesis (the
explicit form of Schoenfeld 1976 belongs to this order); the original von Koch theorem
is stated as π(x) = Li(x) + O(√x · log x), and the difference of one logarithmic factor
between the ψ form and the π form is carried by elementary conversion, not by the cost
of the truncation method (the calibration of Section 7.2 of Chapter 7). The extrapolation
direction of this theorem is “zero information ⇒arithmetic information”, and its premise
is a hypothetical assertion about the location of zeros at finite height.
From this one obtains the error closure criterion: for a finite verification to be upgraded
to a conditional conclusion, it must satisfy four items—statability, recomputability, legality
of the extrapolation direction, and explicitness of the spatial inclusion relation. The
meaning of the fourth item is: an explicit inclusion or approximation relation between the
configuration space covered by the verification and the zero configuration space on which
the extrapolation depends must be stated. For the ζ function, the interval-arithmetic
verification of Platt–Trudgian covers the locations of the zeros of the ζ function themselves
within a given height; this inclusion relation is direct and does not rely on the bridging
involved in Conclusion 2. Therefore, the validity of Conclusion 3 is independent of the
bridging status of Conclusion 2: even if the bridging problem can never be resolved, the
truncated explicit formula theorem still holds as a conditional implication.
The error closure channel is constrained by three hard boundaries: one-sidedness is
irreversible, and an error bound cannot turn one-sided verification into a two-sided decision;
the choice T = √x is constrained by the precision of the truncation method, and deviation
from this point does not improve the main error order; un-numericalized constants do not
constitute a logical gap, since the criterion requires “statable” and “recomputable”, not “a
specific value already stated” and “already recomputed”.
Preserved meaning: Error closure is the legitimate channel converting hypotheses
into conditional conclusions; its validity is independent of the topological-layer bridging
problem; it cannot generate the hypothesis itself.
Easily misread as: The error closure channel “approaches” a proof of the Riemann
Hypothesis. It does not approach one; it shows how the conclusion is delivered when the
hypothesis holds, not how the hypothesis is established.
8.4
Non-interchangeability of the three kinds of statements and
the location of “tool inadequacy”
Conclusion 4 (non-interchangeability of the three kinds of statements).
PROVED Statements about the Riemann Hypothesis fall into three kinds: unconditional
theorems, conditional theorems, and finite verifications. The three have different strengths
and are not interchangeable: a conditional theorem cannot be derived from a finite
verification; an unconditional theorem cannot be derived from a conditional theorem; and
the truth of the antecedent cannot be inferred from the quantity of conditional theorems.
The basis of the third item is the truth structure of material implication: P ⇒Q is
automatically true when P is false, so the truth of a conditional theorem does not vary
with the truth or falsity of P, and its quantity carries no inductive information about
the truth or falsity of P. Treating the quantity of conditional theorems as evidence is
misreading logical implication as inductive support.
“Tool inadequacy” accurately refers to the absence of an argument shape, and has four
components: the uniformization of zero-exclusion estimates; the control of the explicit
39

formula remainder over short intervals; the transfer of statistical hypotheses for families of
L-functions to individual conjectures; and the bridging condition between the configuration
space of verification states and the configuration space of actual zeros. The first three
are technical gaps internal to number theory, whose filling belongs to the category of
“computing more correctly”; the fourth is a boundary condition of argument structure,
whose clarification belongs to logical-layer work and requires no new number-theoretic
theorem. Translating “tool inadequacy” as “insufficient computing power” is categorially
wrong: an increase in computational resources does not change the closure status of the
argument shape, ∂S/∂C = 0. The legitimate value of finite verification lies in excluding
counterexamples and testing algorithms; these two functions are not devalued by the
logical nature of the one-sided channel.
Preserved meaning: The logical-type differences among the three kinds of statements
cannot be dissolved by quantitative accumulation; tool inadequacy refers to the absence
of an argument shape, comprising both a technical gap and a structural boundary.
Easily misread as: The fourth item (the bridging condition) has the same epistemological
status as the first three, thereby suggesting that the suspension of the topological-layer
conclusion weakens the constructive-layer conclusion. It does not weaken it; the conclusions
of the two layers are logically independent, and the inclusion relation required by criterion
(iv) has been stated directly (the approximation metric is not registered; see Section 7.4
of Chapter 7).
8.5
Determinacy assessment and risk statement
Classified by proof strength, the determinate conclusions of this paper are as follows:
the strictness of Conclusions 1 and 3 comes from standard logic and classical analytic
number theory, the proof chains are closed, and there are no dangling hypothesis nodes
(the antecedent of Conclusion 3 is an explicitly flagged hypothesis and does not constitute
a gap in the proof chain). The strictness of Conclusion 2 in its statement space equally
holds; its transplantation to the ζ function is constrained by the bridging condition, which
is an identified open problem, not an implicit presupposition.
There are three matters pending verification or with potential defects. First, the
resolution status of the bridging condition is unknown: the reachability of the implanted
violating objects in the legitimate zero configuration space of the ζ function is unargued,
and the transferability of the structural reading of Conclusion 2 to the ζ function is therefore
suspended. Second, the implicit constants of Theorem 3 have not been numerically
evaluated: the structural statement holds, while the engineering construction of the
explicit form is not completed; the latter does not affect the logical force of the former.
Third, the constructive details of Theorem 2 differ across the different carrying spaces
(zero distribution and sign patterns); the main text presents them in outline, and a fully
explicit formalization belongs to further construction. After the audit of Chapter 7, the
above three items are upheld as originally judged; additionally, three registration-level
records are newly added: the approximation metric between the verification-state space
and the hypothesis-antecedent space is not registered (Section 7.4 of Chapter 7); the
statements of the number of criteria between the introduction and the main text have
been aligned (Section 7.4 of Chapter 7); and the second calibration of the comparative
attribution assertion of Section 6.1 together with a type supplement to the audit standard
(item 6 of Section 7.5 of Chapter 7, including the supplementary registration of reference
[12]). All three are corrections of formulation precision and touch no proved proposition.
40

The risk lies in the direction of overclaiming: treating the topological reading of
Conclusion 2 as a structural conclusion about the ζ function, or treating the conditional
channel of Conclusion 3 as asymptotic support for the antecedent, both constitute level
confusion. The conclusions of this paper do not point to pessimism: they only write down
precisely where progress could occur—if a proof appears, its shape will most likely not be
“more verification”, but “finding an error control that closes” or “finding an independent
argument that generates the antecedent”. Until then, continuing to raise the verification
height is valuable work, but its value should be priced according to the one-sided channel;
the conditional conclusions generated by error closure are legitimate by-products of
verification, not progress toward a universal proof.
Overall conclusion
PROVED Finite verification constitutes only a one-sided channel for a universal statement;
genericity of tail violations holds in the abstract configuration space, and its applicability
to the ζ function is constrained by the bridging condition; error closure is the legitimate
channel converting hypotheses into conditional conclusions, and its validity is independent
of the bridging problem; the three kinds of statements are not interchangeable, and tool
inadequacy refers to the absence of an argument shape, not to a lack of computing power.
Preserved meaning: The three conclusions hold on their respective layers, the layers
are logically independent, and the boundaries are explicitly marked.
Easily misread as: The juxtaposition of the three conclusions means that they form a
progressive chain from verification to proof. They do not form a chain; they are positional
statements on three independent layers, and their juxtaposition serves to prevent mutual
impersonation.
Appendix (verification procedure at the conclusion layer,
replacing a code implementation)
For any assertion claimed as “progress on the Riemann Hypothesis”, the following steps
can be used to check which conclusion layer it falls into and what its boundary is:
Step A: layer attribution. If the assertion concerns the unidirectionality of the truth-
decision channel, assign it to Conclusion 1; if it concerns the topological genericity of a
configuration space, assign it to Conclusion 2, and check whether the bridging condition
is stated; if it concerns the explicit delivery from hypothesis to conclusion, assign it to
Conclusion 3, and check whether the four criteria are satisfied. A single assertion may
touch several layers simultaneously, but the validity at each layer must be registered
independently.
Step B: bridging sensitivity check. If the assertion cites the applicability of Conclusion
2 to the ζ function, check whether the reachability of the implanted violating objects is
argued. If it is not argued, the citation is limited to the empirical function (excluding
escape routes) and must not be marked as a structural conclusion. This restriction does
not reach back to Conclusion 3.
Step C: inductive-support discrimination. If an assertion offers “support” for the
Riemann Hypothesis in the form of the quantity of conditional theorems or the verification
height, check against the truth table of material implication: P ⇒Q is always true when
41

P is false, so the quantity carries no information about the truth value of the antecedent.
Such an assertion is marked as a category confusion.
Step D: tool inadequacy location. If an assertion attributes the absence of a proof to
computing power, check whether the closure status of the argument shape varies with
computational resources. If it does not (∂S/∂C = 0), mark it as a category error, and
indicate which one or which several of the four gaps the absence belongs to.
Step E: comparison baseline check. If an assertion involves comparing two error
bounds or two numerical values, check whether the two compared quantities belong to
the same functional form, the same scale, and the same premise conditions; if not, first
align the baselines by standard conversion, and then compare. One who compares without
registering the comparison baseline is marked as having a registration defect (Section 7.2
of Chapter 7 gives this paper’s own handling sample). Whoever registers in the name
of “the original form of a certain result” bears equal responsibility for the attribution
assertion and the comparison assertion: an error in registering the carrying form is treated
as an error in registering the baseline.
Step F: counting consistency check. If the same object is stated in several places in this
paper (criteria, conditions, boundaries), check whether the counts and contents correspond
one-to-one across the places; where a count drift occurs, mark it as a formulation defect,
and align the remaining places to the first given one (Section 7.4 of Chapter 7 gives this
paper’s own handling sample).
Overall conclusion
PROVED Finite verification constitutes only a one-sided channel for a universal statement;
genericity of tail violations holds in the abstract configuration space, and its applicability
to the ζ function is constrained by the bridging condition; error closure is the legitimate
channel converting hypotheses into conditional conclusions, and its validity is independent
of the bridging problem; the three kinds of statements are not interchangeable, and tool
inadequacy refers to the absence of an argument shape, not to a lack of computing power.
Preserved meaning: The three conclusions hold on their respective layers, the layers
are logically independent, and the boundaries are explicitly marked.
Easily misread as: The juxtaposition of the three conclusions means that they form a
progressive chain from verification to proof. They do not form a chain; they are positional
statements on three independent layers, and their juxtaposition serves to prevent mutual
impersonation.
Appendix (verification procedure at the conclusion layer,
replacing a code implementation)
For any assertion claimed as “progress on the Riemann Hypothesis”, the following steps
can be used to check which conclusion layer it falls into and what its boundary is:
Step A: layer attribution. If the assertion concerns the unidirectionality of the truth-
decision channel, assign it to Conclusion 1; if it concerns the topological genericity of a
configuration space, assign it to Conclusion 2, and check whether the bridging condition
is stated; if it concerns the explicit delivery from hypothesis to conclusion, assign it to
Conclusion 3, and check whether the four criteria are satisfied. A single assertion may
42

touch several layers simultaneously, but the validity at each layer must be registered
independently.
Step B: bridging sensitivity check. If the assertion cites the applicability of Conclusion
2 to the ζ function, check whether the reachability of the implanted violating objects is
argued. If it is not argued, the citation is limited to the empirical function (excluding
escape routes) and must not be marked as a structural conclusion. This restriction does
not reach back to Conclusion 3.
Step C: inductive-support discrimination. If an assertion offers “support” for the
Riemann Hypothesis in the form of the quantity of conditional theorems or the verification
height, check against the truth table of material implication: P ⇒Q is always true when
P is false, so the quantity carries no information about the truth value of the antecedent.
Such an assertion is marked as a category confusion.
Step D: tool inadequacy location. If an assertion attributes the absence of a proof to
computing power, check whether the closure status of the argument shape varies with
computational resources. If it does not (∂S/∂C = 0), mark it as a category error, and
indicate which one or which several of the four gaps the absence belongs to.
Step E: comparison baseline check. If an assertion involves comparing two error
bounds or two numerical values, check whether the two compared quantities belong to
the same functional form, the same scale, and the same premise conditions; if not, first
align the baselines by standard conversion, and then compare. One who compares without
registering the comparison baseline is marked as having a registration defect (Section 7.2
of Chapter 7 gives this paper’s own handling sample). Whoever registers in the name
of “the original form of a certain result” bears equal responsibility for the attribution
assertion and the comparison assertion: an error in registering the carrying form is treated
as an error in registering the baseline.
Step F: counting consistency check. If the same object is stated in several places in this
paper (criteria, conditions, boundaries), check whether the counts and contents correspond
one-to-one across the places; where a count drift occurs, mark it as a formulation defect,
and align the remaining places to the first given one (Section 7.4 of Chapter 7 gives this
paper’s own handling sample).
Falsification and correction record
Original conception: write “no violation found within a finite height” directly as
the conclusion “no violation exists”. Falsification: verification gives only a one-sided
channel—it can halt and deliver a refutation when a counterexample appears, but can
never exclude untested heights by finitely many runs; reading a one-sided decision as a two-
sided conclusion is to pass off semi-decidability as decidability, which is precisely the most
common level confusion surrounding major conjectures. Asset destination: Chapter 2
writes the logical structure of the one-sided channel as an explicit classification of halting
behaviors, gives a three-theorem characterization of the decision channels, and states
clearly the equivalence condition that “the truth set being semi-decidable together with
the falsity set being semi-decidable yields decidability”, explicitly blocking the loophole of
stating only the confirmation channel while omitting the exclusion channel; at the same
time, it disposes together of the alignment of the natural numbers as the quantification
domain, the finite decidability of P(T), and the zero-counting upper bound, so that the
direct applicability of the one-sided channel theorem to the Riemann Hypothesis has no
technical suspension.
43

Original conception: the Littlewood counterexample is only a technical advance of
“pushing the Skewes bound lower”. Falsification: the bounds of Skewes and of Bays–
Hudson are explicit upper bounds for the location of the first sign change; the sign change
itself refutes the universal statement π(x) < li(x); taking the size of the bound as the
core of the conclusion confuses the object being refuted with the precision needed to
locate that object. The value of the upper-bound chain lies not in the spectacularity
of the numbers, but in that it compresses “a sign change exists” into “the sign change
occurs within the range of not exceeding a certain explicit number”. Asset destination:
Chapter 3 states separately “what is refuted” and “what the upper-bound chain gives”,
makes clear that an upper bound is an existence localization rather than an optimality
statement, and writes precisely that what is refuted is a universal intuition, that the
sign-change locations are finite but enormous and beyond any direct computation, while
distinguishing the upper-bound form from the exact position, avoiding the reading of “no
later than” as “equal to”.
Original conception: topological genericity can be transplanted directly to the actual
zero configuration space. Falsification: Theorem 2 proves genericity in “the configuration
space permitted by the verification state”, and whether the ζ-zero configurations fall in
that space depends on a bridging condition that has not been stated; without bridging,
genericity describes only an ideal space and does not point to the real zeros, and the
structural reading degenerates into a topological packaging of pure logical common sense.
Asset destination: after Theorem 2 in Chapter 4, a paragraph “bridging condition and
interpretive boundary” is added, making explicit the definition of the space, the precise
form of the bridging condition, and the interpretive boundary when it fails, and honestly
listing “whether the bridging holds for the ζ function” as an open structural problem; after
the criteria in Chapter 5, an independence note is added, indicating that the extrapolation
direction of error closure (zero information to arithmetic information) and the genericity
of the configuration space are two independent layers, each bearing no argumentative
responsibility for the other; the list of structural gaps in Chapter 6 is correspondingly
supplemented with the fourth item, so that the location of “tool inadequacy” covers this
boundary condition.
Original conception: error closure can upgrade any finite verification to an unconditional
conclusion. Falsification: what closure produces is a conditional conclusion with an
explicit premise, at the cost of a verifiable chain of additional delivery—the error bound
must be statable and recomputable, the extrapolation must not implicitly presuppose an
identical-distribution assumption on unverified regions, and the remainder estimate must
not circularly presuppose the proposition to be proved; claiming an unconditional upgrade
hides the premise inside the unexpanded wording “implicitly computable constants”. Asset
destination: Chapter 5 splits the criteria into three items that can be checked one by
one, gives the source of the constants and a comparative account of the logarithmic
factor relative to the original von Koch error term, makes clear that Theorem 3 delivers a
conditional arithmetic conclusion rather than an unconditional statement, and explicitly
decouples it from the genericity argument of Theorem 2, with the criterion boundary
stating plainly that upgrading a one-sided verification channel into a universal proof
channel is not allowed.
Original conception: enlarging the verification height can change the epistemic status
of the proposition. Falsification: an increase in height only enlarges the size of the
already-tested window; it neither shortens the logical distance to the universal statement
44

nor changes the allocation of proof responsibility; what truly changes the status of a
statement is the auditable conditional chain provided by error closure, not the size of
the window itself. Asset destination: Chapter 6 separately analyzes the misreading
that “the quantity of conditional theorems constitutes inductive support”, pointing out
that material implication is automatically true when the premise is false, so the quantity
of conditional theorems provides no inductive weight concerning the truth value of the
premise, and at the same time corrects the reference of “tool inadequacy” from insufficient
computing power to the absence of a closable argument shape; Chapter 8 accordingly
states the yield of verification height as excluding counterexamples, testing algorithms,
structural readings, and conditional conclusions, rather than as progress toward the truth
of the conjecture, and adds the balancing statement that the verification height itself does
not shorten the distance to a proof, and that only an attached error closure can produce
a conditional arithmetic conclusion.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Platt, David J., and Timothy S. Trudgian. “The Riemann Hypothesis Is True up to
3 × 1012.” Bulletin of the London Mathematical Society 53, no. 3 (2021): 792–797.
[2] Littlewood, J. E. “Sur la distribution des nombres premiers.” Comptes rendus de
l’Académie des Sciences 158 (1914): 1869–1872.
[3] Skewes, S. “On the Difference π(x) −li(x).” Journal of the London Mathematical
Society s1-8, no. 4 (1933): 277–283.
[4] Bays, Carter, and Richard H. Hudson. “A New Bound for the Smallest x with
π(x) > li(x).” Mathematics of Computation 69, no. 231 (2000): 1285–1296.
[5] von Koch, Helge. “Sur la distribution des nombres premiers.” Acta Mathematica 24
(1901): 159–182.
[6] Ingham, A. E. The Distribution of Prime Numbers. Cambridge: Cambridge
University Press, 1932.
[7] Titchmarsh, E. C. The Theory of the Riemann Zeta-Function. 2nd ed. Oxford:
Clarendon Press, 1986.
[8] Edwards, H. M. Riemann’s Zeta Function. New York: Academic Press, 1974.
45

[9] Rosser, J. Barkley, and Lowell Schoenfeld. “Approximate Formulas for Some
Functions of Prime Numbers.” Illinois Journal of Mathematics 6, no. 1 (1962):
64–94.
[10] Rubinstein, Michael, and Peter Sarnak. “Chebyshev’s Bias.” Experimental
Mathematics 3, no. 3 (1994): 173–185.
[11] Conrey, J. B. “The Riemann Hypothesis.” Notices of the American Mathematical
Society 50, no. 3 (2003): 341–353.
[12] Schoenfeld, Lowell. “Sharper Bounds for the Chebyshev Functions θ(x) and ψ(x).”
Mathematics of Computation 30, no. 134 (1976): 337–360.
[13] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 1; Millennium Problems
under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension. Zenodo, 2026.
https://doi.org/10.5281/zenodo.24519634.
[14] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints. Zenodo, 2026. https://doi.org/10.5281/zenodo.24519720.
[15] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction. Zenodo, 2026. https://doi.org/10.5281/zenodo.24519825.
[16] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 4; The Physical Status of
Nondeterminism: Quantifier Semantics, Resource Criteria, and the
Model-Dependence of Complexity-Class Reconstruction. Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546549.
[17] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 5; The Exchange Rate of
Truncation: The Arithmetic Hierarchy of Limit Decidability and
Convergence-Modulus Certificates. Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546640.
[18] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs: From
Predicate Separation to Reading-Bandwidth Rigidity. Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546785.
[19] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 7; Computable Zeta
Function and Zero Enumeration: Certified Computation, Completeness of the
Refutation Channel, and the Trivialization of Measure-Theoretic Characterizations.
Zenodo, 2026. https://doi.org/10.5281/zenodo.24549859.
46

Appendix A. Full Formal Proof of the One-Sided
Channel Theorem and the Halting-Problem Encoding
A.1
Definitions and conventions. A predicate A(n) is called decidable if there exists
a Turing machine that, on any input n, halts within finitely many steps and correctly
outputs the truth value of A(n). A set S is called semi-decidable if there exists a machine
M such that M halts on input s if and only if s ∈S. The domain of quantification is
taken to be the natural numbers; the encoding of a universal statement P is denoted ⌜P⌝.
The constructions below depend only on standard encodings and not on any particular
model of computation.
A.2
Proposition A.2 (Undecidability of the truth set) [PROVED]
Given an arbitrary Turing machine M0, construct A(n) as “M0 does not halt within
the first n steps”; A is decidable (simulating n steps is a finite computation). In this case
∀n A(n) holds if and only if M0 never halts. If S = {⌜P⌝: ∀n A(n)} were decidable, then
the halting problem would be decidable, a contradiction.
Preserved meaning: the undecidability of the truth set of universal statements is
carried by the standard encoding of the halting problem, and constitutes the sole external
input to Theorem A.1.
Easily misread as: undecidability concerns some particular statement, rather than the
entire class of statements.
A.3
Theorem A.1 (One-Sided Channel Theorem, full formal form) [PROVED]
Statement: Let A be decidable. There exists no halting algorithm M which, given
input ⌜P⌝(where P is of the form ∀n A(n)), outputs “true” and halts when ∀n A(n) is
true, and outputs “false” and halts when ∃n ¬A(n) is true.
Proof: Suppose such an M exists. Run M on input ⌜P⌝: M must halt, and it outputs
“true” if and only if ⌜P⌝∈S. Hence S would be decidable, contradicting Proposition A.2.
This completes the proof.
Preserved meaning: the confirmation and falsification channels for the truth and falsity
of universal statements cannot both be mechanized simultaneously; the nonexistence of
the confirmation channel is carried directly by the two-sided form.
Easily misread as: the algorithm’s behaviour on false statements is unconstrained and
therefore tacitly permitted, thereby weakening the conclusion.
A.4
Corollary (Nonexistence of the one-sided confirmation channel) [PROVED]
Suppose there exists an algorithm that halts and outputs “true” on every true statement
of the form ∀n A(n) (with no requirement on its behaviour for false statements). Running
this algorithm in parallel with the enumeration channel for the complement—successively
checking A(1), A(2), . . . , and halting as soon as some ¬A(n) is discovered—exactly one
channel halts, and the truth value is decided according to the output. This yields a
two-sided algorithm, contradicting Theorem A.1. Therefore the confirmation channel does
not exist. This is precisely the mechanized formulation of the principle that “a single
counterexample suffices for falsification, whereas arbitrarily many positive instances do
not constitute confirmation”: the enumeration channel is the falsification channel, and the
confirmation channel does not exist.
Preserved meaning: the asymmetry of semi-decidability is written as an explicit
classification of halting behaviour, with the attribution of responsibility on the confirmation
and falsification sides each being separately closed.
Easily misread as: positive instances have no evidential value whatsoever; such value
does exist, but it does not amount to a truth-value decision.
47

Appendix B. Formalization of the Genericity of Tail
Violations and the Bridging Condition
B.1
Space setting. Let X be a complete metric space, in which each point X carries a
record of behaviour. For each height T, the condition “the record below T contains no
violation” defines a closed set FT (the finiteness of the recording conditions guarantees that
it is an intersection of finitely many closed conditions). Fix T0, and equip the subspace
F(T0) with the induced metric; by the completeness of closed subspaces it remains a
complete metric space.
B.2
Theorem B.1 (Genericity of tail violations) [PROVED]
Statement: let V be the set of all X ∈F(T0) that exhibit a violation at some height
above T0; then V is an open dense subset of F(T0), and its complement (records that
never exhibit a violation) is a meager set.
Proof: the argument proceeds in three steps, with the premise attribution of each step
registered item by item.
(Openness) Fix one concrete violation within the bounded interval (T0, T1). By the
local finiteness of the record, it is a conjunction of finitely many open conditions; the
occurrence of at least one violation within this interval is a union over finitely many
candidate positions, and hence is an open set. Premise attribution: local finiteness of the
record (first item of 4.1).
(Density) Take any X ∈F(T0) and any neighbourhood U. By the low-segment stability
of the record, there exist T1 > T0 and X′ ∈U such that X′ and X agree in their records
below T0, and a violation is implanted within the interval (T0, T1); then X′ ∈F(T0) (the
low-segment record is unchanged, so there is still no violation below T0), and X′ ∈V .
Hence V is dense. Premise attribution: low-segment stability of the record (second item
of 4.1).
(Meagreness) Since V is both open and dense, its complement F(T0) \ V is closed and
contains no nonempty open set; being closed and nowhere dense, it is meager. This step
is a direct transcription of the definition and does not invoke Theorem D.1 of Appendix
D. The function of Theorem D.1 in the present paper is merely background exposition:
namely, that F(T0), as a complete metric space, cannot be expressed as a countable union
of meager sets. The present proof uses only the elementary fact that a union of dense
open sets is again dense and open, in accordance with the treatment in Section 4.2 of the
main text.
■
Preserved meaning: within any state of “no counterexample discovered as yet”, the
configurations with no counterexample ever contain no nonempty open set, while con-
figurations in which a counterexample occurs can be found in every nonempty open
neighbourhood; the premise of each step of the proof can be independently identified in
4.1.
Easily misread as: genericity supplies frequency or probability information, or genericity
directly asserts that the genuine object must exhibit a violation; or the argument for
meagreness depends on the intersection form of the Baire theorem—the present paper
does not invoke that form, and meagreness follows by direct transcription of the definition.
B.3
Bridging condition (registration B.2) [PROGRAMMATIC]
The bridging condition consists of two clauses. (B-i) The actual zero record of the
ζ function (or its truncated record below T0) belongs to X. (B-ii) The construction
implanting a violation can be realized within some nonempty open set containing that
record. One feasible choice of space: take the completion of the discrete set of points
48

satisfying the zero-counting upper bound N(T) ≤c1T log T + c2 log T + c3 (constants as
in Appendix C) and agreeing with ζ in the record below T0. In this space, moving a single
zero off the critical line destroys neither the counting upper bound nor the low-segment
record, so both (B-i) and (B-ii) hold and Theorem B.1 applies. If one further requires
that each point correspond to the zero configuration of some L-function, then (B-ii)
depends on the existential structure of the family of L-functions, which is an independent
number-theoretic problem; this appendix does not claim to resolve it. For the ζ function
itself, whether the bridging holds completely is registered as an open structural question,
and its decision does not constitute a premise of any downstream argument of the present
paper.
Preserved meaning: the boundary of applicability of the genericity reading is explicitly
delimited—Theorem B.1 holds strictly within its own space, and its reference to ζ is
registered in conditional form.
Easily misread as: the bridging has been proved to hold, or genericity has been proved
to apply to the genuine zero configuration.
Appendix C. Explicit Constants of the Truncated
Explicit Formula
C.1
Theorem C.1 (Truncated Explicit Formula Theorem,
Explicit Constant Form) [PROVED]
Statement: Let 2 ≤T ≤x, and suppose that all nontrivial zeros of ζ with |γ| ≤T lie
on β = 1/2. Then
ψ(x) = x −
X
|γ|≤T
xρ
ρ −log 2π −1
2 log
 1 −x−2
,
and ψ(x) = x + R, where
|R| ≤c1
√x log2 T + c2
x log2(xT)
T
,
with c1, c2 being absolute explicit constants.
Source of the constants: The constant c1 is derived via Abel summation in Appendix
F from the explicit upper bound on the zero-counting function (an explicit estimate of
the form N(T) ≤(T/2π) log(T/2π) + c′ log(T/2π) + c′′ given by Rosser–Schoenfeld); the
leading coefficient arises from the antiderivative 1
2 log2 t of
R
log t/t. The constant c2 is
derived from the classical upper bound for ζ′/ζ (see the registration in Appendix F.2 for
the citation tier). The digit-by-digit numerical values of the constants are subject to the
explicit tables in the cited literature; this appendix provides the structure, the sources,
and the recomputable path.
Taking T = √x (for large x) yields ψ(x) = x + O(√x log2 x): this order of magnitude
is the same as the classical von Koch bound for the ψ-function under the Riemann
hypothesis (the explicit form in Schoenfeld 1976, |ψ(x) −x| < √x(log x)2/(8π), belongs
to this order of magnitude).
The original theorem of von Koch (1901) is stated as
π(x) = Li(x) + O(√x log x); the difference of one logarithmic factor between the ψ-form
and the π-form is borne by an elementary conversion (the calibration in Section 7.2 of the
49

main text) and does not constitute an essential loss of the truncated tail. The margin of
the truncation method lies at the level of the constants: c1 and c2 are derived directly
from first-order information, without second-order refinement, and still admit room for
optimization.
Remark 8.1 (Preserved meaning). Zero information accompanied by explicit error bounds
can be exchanged for conditional conclusions about arithmetic functions, with constants
that are statable, recomputable, and of clear provenance.
Remark 8.2 (Easily misread as). The constants of the error term have already been
computed digit by digit in this paper (they have not been computed, and are registered
as engineering construction); or that the “extra” logarithmic factor in the ψ-form bound
suggests that the zero information is insufficient to support a von Koch-type conclusion
(see the calibration in Section 7.2 of the main text: this factor belongs to the ψ/π
form conversion, and the truncated estimate attains the classical order of magnitude at
T = √x).
Appendix D. The Baire Category Theorem
D.1
Theorem D.1 [PROVED]
In a complete metric space, the intersection of countably many dense open sets is still
dense.
Proof sketch. Let {Un} be a sequence of dense open sets and let V be an arbitrary open
set. By induction, choose a sequence of closed balls Bn: the closure of B1 is contained
in V ∩U1 with radius less than 1; the closure of Bn+1 is contained in the interior of Bn
intersected with Un+1, with radius less than 1/(n + 1). Density guarantees that each step
is possible, the sequence of centers forms a Cauchy sequence, and completeness yields a
limit point lying in V ∩(T
n Un). Hence the intersection is dense.
Standard form at the point of use. If a set is the union of countably many dense
open sets, then this union is a dense open set, and its complement is a meager set.
Preserved meaning. The determination of meagerness is reduced to the operational
form “whether the complement is a union of dense open sets,” which is directly invoked
by Theorem B.1.
Easily misread as. Baire genericity implies largeness in the measure-theoretic sense, or
implies high probability under random selection.
Appendix E. Upper Bounds for the Zero-Counting
Function
Proposition 8.3 (Proposition E.1, PROVED). For T ≥2,
N(T) = T
2π log T
2π −T
2π + O(log T).
Key points of the derivation: the function ξ(s) = 1
2s(s −1)π−s/2Γ(s/2)ζ(s) is entire,
and ξ(1/2 + it) is an even real-valued entire function of t. By the argument principle,
N(T) equals the increment of the argument of ξ(1/2 + it) over t ∈[0, T], divided by 2π.
Decompose ξ into a Γ-factor and a remaining factor: Stirling’s formula applied to Γ(s/2)
50

yields the main term T
2π log T
2π −T
2π +O(1); the Euler product for ζ gives log |ζ| = O(log T)
(for Re s ≥2 this is controlled directly by the series, and for Re s ∈[−1, 2] by Jensen’s
formula together with an induction on the zero count), so the remaining factor contributes
O(log T) to the argument. This paper uses only the upper-bound direction
N(T) ≤c1T log T + c2 log T + c3.
Preserved meaning: the counting upper bound is the input to every truncation control
in the explicit formula, and the upper-bound direction is weaker than the asymptotic
equality, yet sufficient to support all downstream estimates.
Easily misread as: the proposition provides an exact counting formula rather than an
upper bound, or the O(log T) term is negligible in the applications of this paper.
Appendix F. Abel Summation Details of the Truncation
Estimate
F.1
Lemma F.1 (Control of the sum over zeros) [PROVED]
By Proposition E.1 and Abel summation:
X
|γ|≤T
1
|ρ| = N(T)
T
+
Z T
2
N(t)
t2
dt + O(1) = 1
2π log2 T + O(log T),
where the leading coefficient arises from the logarithm-squared term of
R
1
2π
log(t/2π)−1
t
dt.
F.2
Lemma F.2 (Truncation error) [PROVED]
ψ(x) = x −
X
|γ|≤T
xρ
ρ −log 2π −1
2 log
 1 −x−2
+ O
x log2(xT)
T

.
Key points of the derivation: the Perron formula is applied with kernel xs/s and truncation
height T, and the contour is shifted to the right across all poles to Re s = −1. The residues
yield the main term x and all zero terms with |γ| ≤T; the horizontal segments contribute
O
 x log2(xT)/T

, which follows from the classical estimate |ζ′/ζ(σ + it)| ≪log2 t. The
complete form of this bound holds when σ ≥−1/2 and the distance from t to the ordinates
of the zeros is ≫1/ log t; the tools of the derivation are N(t + 1) −N(t) ≪log t and
Jensen’s formula. For the proof, see the corresponding lemma in Chapter 3 of Titchmarsh
(1986) (or the corresponding result in Ingham (1932)). This paper cites it as a classical
result; the intermediate estimates for the contour shift are omitted, and the role of this
appendix at that point is a proof sketch rather than a fully formalised derivation. The
vertical segment Re s = −1 gives an O(log x) term. Combining the two lemmas yields
Theorem C.1, in which the factor √x comes from |xρ| = √x on the critical line, and the
factor x/T comes from the height truncation of the horizontal segments.
Preserved meaning: the two terms of the error closure have independent sources——the
sum over zeros gives the principal factor √x, and the truncation gives the decay factor
x/T——so that taking T = √x makes the two of the same order and the structure simplest.
The log2 t bound is registered as a classical result, with region of validity σ ≥−1/2 and
51

distance ≫1/ log t from the zero ordinates; the constant and the functional form can be
recomputed step by step from the cited literature, satisfying criterion (ii).
Easily misread as: the truncation error arises from divergence of the zero series, or
the factor x/T depends on distributional hypotheses about zeros in unverified regions; or
the log2 t bound holds throughout the plane and its constant has been computed in this
paper. None of these hold: the bound has an explicit region of validity, and the constant
is registered at the level of a literature citation.
Appendix G. A Recomputable Verification Workflow
(Algorithm Description)
G.1
Registration G.1 [PROGRAMMATIC]
The recomputability of finite verification is carried by a three-step workflow, each
step being a finite computation. The first step is zero localisation: scanning along the
critical line over Gram intervals by means of the Riemann–Siegel formula, where interval
arithmetic guarantees a strict sign determination of the function values within each
isolating interval. The second step is counting closure: the Turing method compares the
lower bound on the number of zeros obtained from the separation of Gram points with
the upper bound on the count furnished by the argument principle, and their agreement
proves that no zero is omitted within the interval. The third step is real-part verification:
for each localised zero, interval arithmetic verifies that its real-part interval contracts to
1/2. The outputs of the three steps jointly constitute the decision certificate for P(T),
whose length and running time grow polynomially in T. This appendix produces no
numerical values; whenever numerical observations are involved, the source is registered
throughout as “machine check of this paper (self-attested)”, which is evidence rather than
a theorem and must not be entered into the constants of any error term.
Preserved meaning: the two criteria of recomputability and statementhood for verifica-
tion are realised as a three-step finite workflow, and the notion of a certificate renders
“verification” an auditable object.
Easily misread as: the existence of the workflow is equivalent to upgrading a one-sided
channel into a two-sided channel, or numerical evidence may directly serve as a theorem
constant.
52
