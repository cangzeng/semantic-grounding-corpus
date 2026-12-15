Semantic Grounding 0C; Stability of Meaning and
the Separation of Criteria - Mathematical Certainty
and Empirical Certainty from the Perspective of
Rewriting Systems
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 15, 2026
Abstract
Mathematical propositions appear certain, and the source of that certainty has
long been accounted for in two ways: either it is assigned to abstract objects inde-
pendent of the mind, or it is assigned to the conventions of an axiom system. Both
answers place the question in “origin”. This paper moves the question to structure:
when does a system constituted by operations give each of its items a unique mean-
ing? Taking term rewriting systems as the formal carrier, the paper defines meaning
as the normal form of reduction, and proves that a total and single-valued meaning
map exists if and only if the system is weakly normalising and confluent (Theorem 1);
that the two conditions are independent and that all four combinations are realisable
(Theorem 5); that global confluence is decided by inspecting finitely many critical
pairs (Theorem 3); and that a left-linear system without critical pairs is confluent
even though termination is not required (Theorem 4).
Checkability has bound-
aries: no algorithm decides whether the two conditions hold together (Theorem 7);
there are finite systems whose strong termination is true but unprovable in Peano
arithmetic (Theorem 8); and in any consistent system able to represent elementary
arithmetic, the truth of the system cannot be defined inside the system (Theorem 9).
With the factorisation system on a ring of integers as the instance, confluence
is proved equivalent to unique factorisation and to class number one, its failure
being witnessed by an explicit critical pair (Theorem 10); and in natural deduction
with implication alone, detour elimination is known to be strongly normalising and
confluent, so every proof has a unique normal form (Theorem 6). On this basis
the paper separates syntactic from empirical criteria: the verdict of the former
does not depend on an unlocatable conjunct and can therefore accumulate, whereas
refutation under the latter cannot locate the error, and minimal correction sets may
number exponentially many and be mutually incomparable (Theorem 11).
The
“split between mathematics and physics” then receives a formulation that does not
appeal to disciplinary culture: the two certainties differ not in degree but in whether
the verdict can close inside the syntax. The paper decides no concrete mathematical
proposition and takes no stand on the ontological status of mathematical objects.
Keywords: rewriting system; strong termination; confluence; normal form; decid-
ability; criterion; mathematical certainty; empirical test
1
1
Introduction
1.1
The shape of the problem
“Two plus two equals four” and “this leaf is green” are both true, but their truth is not
redeemed on the same level. The second depends on the chemistry of chlorophyll, on the
spectrum of the light source and on the visual system of the observer; change any one of
them and the sentence may become false. The first seems to depend on no empirical fact
at all: it holds in every situation one can conceive, and once it holds it is not withdrawn.
The difference is usually put as “the necessity of mathematics”. But necessity is a word
about the result, not an explanation. What has to be answered is: what structure makes
some propositions, once established, impossible to overturn by later experience, while
the establishment of others is always provisional? This paper argues that the question
can be answered precisely without introducing any special cognitive faculty, by putting
“meaning” and “stability” inside one formal framework.
The device is to treat a body of knowledge as a machine made of operations: the
system holds symbolic expressions, and operations rewrite expressions into other expres-
sions. Meaning is not a label assigned to an expression; it is the position at which the
expression finally comes to rest under the operations. This paper calls that position the
normal form, and calls “the normal form exists and is unique” the stability of meaning.
Inside this framework, “why is a mathematical proposition certain” is rewritten as “what
kind of operating system gives every item a unique normal form”. That is a structural
question, and it can be proved or refuted.
1.2
Two existing answers and their costs
The Platonic answer places mathematical objects in a realm independent of the human
mind, and the mathematician’s activity is discovery rather than invention. This answer
explains the universality and the binding force of mathematics directly: they are the same
in every culture because they describe one reality that does not depend on culture. The
cost is epistemological: if mathematical objects are wholly independent of the physical
world and of the mind, how does a mind made of matter come into contact with them?
The mechanism of that contact cannot be stated, and a realism that cannot state the
mechanism of contact pays a price in explanatory power.
The formalist answer defines truth relative to an axiom system: a proposition is
true in the system exactly when it is derivable from the axioms by legitimate inference.
This answer avoids the contact problem, and the cost is that it cannot well explain the
disputes that actually occur in mathematical practice. The dispute over the continuum
hypothesis in set theory, and the strong consensus in number theory that certain open
conjectures “ought to be true”, both show that a mathematician’s judgement is not always
a judgement “relative to some axiom system”. If truth were fixed entirely by the choice of
axioms, then changing the axioms would be like changing the rules of a game and there
2
would be no question of who is right; but mathematical practice plainly does not work
that way.
The two answers share one presupposition: both try to name an “origin”, either reality
or convention. This paper does not add a third origin. It cancels the form of the question
and asks a weaker and more testable one: under what conditions does an expression of an
operating system have a unique reading? The answer involves neither the independent
existence of objects nor the artificiality of conventions; it involves only the relations among
operations.
1.3
The approach, and what the paper does not claim
The approach has three stages.
The first gives the formal framework and the core
theorems: meaning is defined as the normal form, the existence and uniqueness of the
meaning map is proved to be exactly equivalent to strong termination plus confluence,
and the local criteria for the two conditions, their independence, and the boundary of
checkability are given. The second stage treats one instance: the factorisation operation
on a ring of integers, where confluence is exactly equivalent to unique factorisation, and
the failure of unique factorisation is witnessed by a concrete critical pair. The third stage
uses the framework to separate two kinds of criteria, syntactic and empirical, and draws
one provable consequence of the separation.
To avoid misunderstanding, four disclaimers come first.
First, the paper does not claim that mathematical objects do not exist, nor that
they do.
A normal form is not an object; it is the resting position of an expression
under operations.
Saying “meaning is the normal form” does not answer “what is a
number”, it answers “under what conditions does an expression have a unique reading”.
The ontological question is suspended, not solved.
Second, the paper does not claim that all mathematical practice is rewriting.
A
rewriting system formalises the phenomenon “a reading determined by operations”; it
covers definitional unfolding, computation, simplification and elimination, a large family
of activities, but it does not cover the genesis of conjectures, the invention of concepts
or the discovery of proofs. The process of discovery lies outside the scope of this paper,
which treats only how expressions already written down acquire a determinate reading.
Third, the paper decides the truth value of no concrete conjecture, the Riemann
hypothesis included. That hypothesis is mentioned as an example of a “verdict boundary”,
not as a thesis.
Fourth, the paper does not claim that physics reduces to mathematics, nor that
mathematics reduces to physics. The conclusion of Section 6 concerns a difference in the
logical form of two kinds of criteria, not the ontological belonging of two kinds of objects.
1.4
Method: why theorems carry the weight
One arrangement needs to be stated, because it fixes the style of the paper.
Philosophical papers usually advance by argument: state a claim, give reasons, answer
objections. The trouble with that style is that the strength of a reason is hard to measure;
a reader cannot tell how strong a claim a reason actually supports. This paper therefore
adopts another arrangement: whatever can be written as a theorem is written as a
theorem; whatever is written as a theorem lists all its conditions; whatever has no theorem
behind it is marked explicitly as interpretation rather than conclusion.
3
The arrangement has one direct benefit: the conditions of the theorem are the con-
ditions of the conclusion. Theorem 1 says that a unique reading is equivalent to the
conjunction of two conditions, so the scope of the phrase “a mathematical proposition
has a determinate reading” is bounded by those two conditions; wherever they fail, the
phrase does not hold, and the paper does not claim that it holds. Theorem 11 says that
observation cannot locate, so the strength of “a physical verdict cannot be decided by
data alone” is exactly the strength of that theorem, no more and no less.
The arrangement also has a cost.
It narrows the coverage: the part that can be
written as theorems is a small part of mathematical activity, and the rest can only be
handled in prose. But narrow and testable is better than broad and untestable. A claim
that a concrete counterexample can overturn deserves discussion more than a claim that
can only be rejected wholesale.
The paper therefore puts one question to every section: in this section, which sen-
tence is backed by a theorem and which is only interpretation? A reader who finds an
interpretation presented as a conclusion has found a substantive error in the paper, not
a matter of phrasing.
1.5
Structure
Section 2 gives the formal framework: term rewriting systems, the two conditions, the
definition of the meaning map, and a note on the use of the word “stable”. Section 3 proves
the two conditions of meaning, their local criteria, their independence and the orthogonal
case. Section 4 discusses the three boundaries of checkability: joint decidability fails,
the proof of termination may exceed the inductive resources of the system itself, and
truth cannot be defined inside the system.
Section 5 gives the instance on a ring of
integers, proves the equivalence of confluence with unique factorisation, and gives a
concrete computation in an imaginary quadratic field as the witness of failure. Section 6
separates syntactic from empirical criteria, proves the theorem on the non-uniqueness of
minimal correction sets, and states the precise sense of the “split”. Section 7 sets the
position against several competing positions one by one. Section 8 closes and lists the
boundaries of the paper.
Every result proved here uses elementary methods only: structural induction, well-
founded induction, diagonalisation and explicit construction. Every classical result cited
is attributed in the text; every result proved here is given either a complete proof or an
explicit marking as a sketch.
The language and the sources of a few facts are settled at the end of this section, the
numbers agreeing with the reference list at the end of the paper. [1] The textbook of
Baader and Nipkow is the standard reference for the terminology of Section 2 and the
criteria of Section 3; [2] the incompleteness paper of Gödel is the original source of the
third boundary in Section 4; [3] the number theory text of Ireland and Rosen gives the
definitions of quadratic fields and class numbers used in Section 5; [4] the independence
result of Kirby and Paris supports the arithmetic content of Theorem 8; [5] the original
paper of Knuth and Bendix is the source of the critical-pair criterion of Theorem 3; [6]
Proofs and Refutations of Lakatos gives the fallibilist comparison of Section 7; [7] the
confluence paper of Newman is the source of Theorems 1 and 2; [8] the monograph of
Prawitz on natural deduction is the basis of the normalisation of Theorem 6; [9] the tree
rewriting paper of Rosen gives the orthogonality theorem, Theorem 4; [10] the paper of
Tarski on the concept of truth is the source of Theorem 9; [11] the paper of Wigner gives
4
the background of the “effectiveness” question in Section 7; [12] the survey of Huet on
confluence theory supplements the modern formulation of the criteria of Section 3; [13]
the rewriting monograph of Terese gives the technical background of the factorisation
systems of Section 5. These thirteen items serve for orientation only; no assertion of this
paper depends on the details of any of their proofs.
2
The formal framework
2.1
Terms and rewriting
Let Σ be a finite set of function symbols, each with a fixed arity, and let V be a countably
infinite set of variables. The set of terms generated by Σ and V is written T. A term is
a finite tree of symbols stacked according to the arity rules. If σ is a map from variables
to terms, tσ denotes the result of replacing the variables of t simultaneously by the terms
prescribed by σ. If C is a term with a single hole, called a context, C[t] denotes the term
obtained by filling the hole with t.
A rewrite rule is an ordered pair l →r where l and r are terms, l is not a single
variable, and every variable occurring in r occurs in l. A rewrite system R is a finite set
of rules. The rewrite relation →is defined by: t →t′ exactly when there are a rule l →r
in R, a substitution σ and a context C with t = C[lσ] and t′ = C[rσ]. Intuitively, →is
the whole family of operations “at any subterm position, replace a fragment matching a
left-hand side by the right-hand side”.
Let →∗be the reflexive transitive closure of →, read “reaches by finitely many reduc-
tion steps”, and let ↔∗be the symmetric transitive closure, read “is convertible to”. A
term t is a normal form if it contains no reducible subterm. If a normal form u satisfies
t →∗u, then t has a normal form. Note that “has a normal form” and “has a unique
normal form” are different properties, and the core theorems of this paper concern the
latter.
2.2
The two conditions
Definition 1 (Strong termination). A rewrite system R is strongly terminating if there
is no infinite sequence t0 →t1 →t2 →· · · .
The dual characterisation of strong termination is well-foundedness: regarding →as
a binary relation on terms, strong termination says that the relation is well founded,
so well-founded induction may be used to prove properties of terms. This fact is used
repeatedly in the proofs of Section 3.
Definition 2 (Confluence). R is confluent if for all terms t, u, v, whenever t →∗u and
t →∗v, there is a term w with u →∗w and v →∗w.
Confluence says: starting from one term and reducing along different paths, the
difference between the paths can always be eliminated afterwards. It is the precise form
of “the result does not depend on the path”.
Definition 3 (Local confluence). R is locally confluent if for all t, u, v, whenever t →u
and t →v in one step, there is w with u →∗w and v →∗w.
5
Local confluence inspects one-step forks only, hence is a finite object of inspection;
confluence inspects forks of arbitrary length, hence is a global assertion.
The bridge
between them is Theorem 2 of Section 3.
Definition 4 (Orthogonality). Rules l1 →r1 and l2 →r2 form a critical pair if a non-
variable subterm of l1 unifies with l2. R is left-linear if in the left-hand side of every rule
each variable occurs at most once. R is orthogonal if it is left-linear and has no critical
pair.
Orthogonality is a purely syntactic condition: it inspects the shape of left-hand sides
and the overlaps among them, and needs no reasoning about reduction behaviour.
2.3
The meaning map
Definition 5 (Meaning map). A map J·K : T →T is a meaning map of R if (i) for
every term t, JtK is a normal form; (ii) for every term t, t →∗JtK; (iii) J·K is total and
single-valued; (iv) for every term t and every normal form u, if t →∗u then JtK = u.
Condition (ii) says that meaning is not an added label but the position that reduction
actually reaches; condition (iii) says that every item has a meaning and only one; condition
(iv) says that this meaning cannot be an arbitrary choice among the reachable normal
forms, it must be the one normal form. The four together say exactly: every expression
has a unique reading determined by the operations.
An immediate observation: if a meaning map exists, then every term has at most one
normal form. The reason is that if normal forms u and v are both reachable from t, then
by (iv) JtK = u and JtK = v, so u = v. The observation shows that Definition 5 already
contains the spirit of confluence; Theorem 1 will show that it is exactly equivalent to the
conjunction of the two conditions.
2.4
On the use of the word “stable”
This paper uses “stable” for the property that the normal form exists and is unique, and
not for any dynamical property evolving in time. The reason for the word is that every
step of a reduction has to choose among several reducible positions and several available
rules, and the choices constitute a perturbation; if the final position does not depend
on these choices, the position is called stable. The perturbation here is combinatorial
and involves no time, energy or probability. Everywhere in this paper “stable” may be
replaced, without change of meaning, by “path-independent”, which is the plainer phrase.
The word is kept because it points at a more general phenomenon: a system may have
many local degrees of freedom and yet only one destination globally. The whole task of
this paper is to state that phenomenon precisely inside a syntactic system, and to state
its limits precisely.
2.5
Why this carrier
There are several ways to formalise “a reading determined by operations”: one may take
algebraic theories and their models, one may take categories and universal properties,
and one may take the rewriting systems used here. Rewriting systems are chosen for
three reasons, all of them concerning checkability.
6
First, the two key conditions are syntactic, and can be checked or refuted on finite
objects. The localisation of confluence (Theorems 2 and 3) reduces a global assertion to
a finite inspection, which need not hold in other carriers.
Second, failure in a rewriting system can be witnessed by a finite object. A failure
of confluence is always witnessed by a pair of concrete terms and two concrete reduc-
tion paths, with no appeal to infinity. This becomes very clear in the computations of
Section 5.
Third, a rewriting system is weak enough to presuppose no ontology of mathematical
objects. It speaks of symbols and substitutions, not of what symbols denote. This is a
deliberate restraint: the weaker the framework, the harder it is to accuse it of smuggling
the conclusion into the premises.
3
The two conditions of meaning
3.1
Existence and uniqueness: Theorem 1
Theorem 1 (Existence and uniqueness of the meaning map). Let R be a finite rewrite
system. Then R has a meaning map if and only if R is weakly normalising (every term
has a normal form) and confluent. When both conditions hold, the meaning map is unique
and has the following universal property: every map f : T →D constant on convertibility
classes factors uniquely through J·K.
Preserved meaning: the two-way equivalence stated in “existence and uniqueness of the
meaning map”: both directions hold on the given class, and dropping either leaves a
one-sided implication. Misreading: using one direction alone as a sufficient condition.
Proof. Four steps.
(i) Existence, for sufficiency. Let R be weakly normalising. For any term t, choose a
normal form u reachable from t and set JtK = u. Conditions (i) and (ii) of Definition 5
hold.
(ii) Uniqueness, for sufficiency. Let u and v both be normal forms reachable from
t.
By confluence there is w with u →∗w and v →∗w.
Since u and v contain no
reducible subterm, any reduction sequence starting at u has length zero, so w = u;
likewise w = v. Hence u = v. Every term therefore has at most one normal form, and
with weak normalisation exactly one. Conditions (iii) and (iv) hold.
(iii) Necessity. Let J·K exist. By (i) and (ii) every term reaches a normal form, so R is
weakly normalising. Let t →∗u and t →∗v. Put w = JtK. From u →∗JuK and condition
(iv) applied to t we get JuK = JtK, hence u →∗JtK, and likewise v →∗JtK. So u and v
have a common reduct and confluence holds.
(iv) Universal property. Let f be constant on convertibility classes. Define ¯f(n) = f(t)
where t is any term with normal form n. The assignment does not depend on the choice
of t: if t and t′ both have normal form n, then t ↔∗t′, so f(t) = f(t′). Hence f = ¯f ◦J·K,
and ¯f is uniquely determined by f on the image of J·K.
The content of Theorem 1 can be put in one sentence: the existence of a unique reading
is exactly the simultaneous holding of “there is a destination” and “the destination does
7
not depend on the path”. It is neither an assertion about objects nor an assertion about
conventions, but an assertion about relations among operations.
Note that the hypothesis of Theorem 1 is weak normalisation, not strong termination.
The distinction is substantive and is taken up next.
3.2
The place of strong termination: Proposition 1
Proposition 1. If R is strongly terminating then R is weakly normalising; the converse
fails. Moreover, under weak normalisation and confluence, R is strongly terminating if
and only if every reduction strategy reaches the value of the meaning map.
Preserved meaning: a one-way implication together with an equivalence characterisation:
strong termination implies weak normalisation and not conversely; under weak normalisa-
tion and confluence, strong termination is equivalent to “every reduction strategy reaches
the value of the meaning map”. Misreading: treating weak normalisation as a synonym
of strong termination.
Proof. First half. Strong termination says there is no infinite reduction sequence. The
one-step reducts of a term are finite in number, since subterm positions are finite, rules
are finite and each match gives at most one substitution; so if the reduction tree of a
term were infinite, König’s lemma would give an infinite path in it, contradicting strong
termination. The reduction tree is therefore finite, has a leaf, and a leaf is a normal form.
The converse fails on the system with rules a →b and a →a: a has the normal form
b, but the sequence a →a →a →· · · is infinite. Second half: if the system is strongly
terminating, any strategy produces a finite sequence whose last term is a normal form
and, by the uniqueness of Theorem 1, equals JtK; conversely, a strategy that does not
terminate yields an infinite reduction sequence, contradicting strong termination.
Proposition 1 draws a line that recurs throughout the paper. Weak normalisation
says “some path reaches the meaning”; strong termination says “every path reaches the
meaning”. The former is existential, the latter universal. A system may have meaning
without security: the meaning is there, but one has to choose the right path to get it.
The former corresponds to “there exists a proof”, the latter to “no legitimate derivation
goes astray”. When this paper speaks of stability it takes the stronger sense, because only
that sense corresponds to cognitive risk-freeness: a reading that appears only on some
paths is not a reading given by the system but a reading given by the choice of path.
3.3
The local criterion: Theorem 2
Theorem 1 reduces the existence of meaning to confluence, but confluence is a global as-
sertion about reductions of arbitrary length and cannot be inspected directly. Theorem 2
brings it down to one step.
Theorem 2 (Local confluence criterion). If R is strongly terminating, then R is confluent
if and only if R is locally confluent.
Preserved meaning: the two-way equivalence stated in “local confluence criterion”: both
directions hold on the given class, and dropping either leaves a one-sided implication.
Misreading: using one direction alone as a sufficient condition.
8
Proof. Local confluence immediately gives one half of confluence, a single step being a
special case of →∗. What must be proved is the other direction: strong termination plus
local confluence gives confluence. Induct on t along the well-founded relation →, the
induction hypothesis being: for every proper reduct s of t and all u, v, if s →∗u and
s →∗v then u and v have a common reduct.
Let t →∗u and t →∗v. If one of the two has length zero the conclusion is trivial.
Otherwise write t →t1 →∗u and t →t2 →∗v. By local confluence there is w0 with
t1 →∗w0 and t2 →∗w0. Apply the induction hypothesis to t1, a proper reduct of t: from
t1 →∗u and t1 →∗w0 there is w1 with u →∗w1 and w0 →∗w1. Apply it to t2: from
t2 →∗v and t2 →∗w0 →∗w1 there is w with v →∗w and w1 →∗w. Then u →∗w1 →∗w
and v →∗w.
The methodological point of Theorem 2 is that an assertion about all paths is reduced
to an assertion about one-step forks. And the number of one-step forks is finite: it depends
only on how the left-hand sides of rules overlap, not on how far a reduction goes. This is
the first form of checkability.
3.4
Finite inspection: Theorem 3
Theorem 2 brings confluence down to local confluence, but local confluence is still an
assertion about arbitrary terms t. Theorem 3 brings it down further, to the inspection
of finitely many critical pairs.
Theorem 3 (Critical-pair criterion). Let R be strongly terminating. Then R is confluent
if and only if every critical pair of R is joinable.
Preserved meaning:
the two-way equivalence stated in “critical-pair criterion”: both
directions hold on the given class, and dropping either leaves a one-sided implication.
Misreading: using one direction alone as a sufficient condition.
Proof (sketch). It suffices to show that if every critical pair is joinable then R is locally
confluent, and then apply Theorem 2. Let t →u and t →v be two steps. If they
act on disjoint subterm positions they commute, and taking w to be the term obtained
by applying both gives u →w and v →w.
If they act on the same position with
different rules, the two left-hand sides overlap there and by Definition 4 form a critical
pair, whose joinability is exactly what is wanted. If they use the same rule with different
substitutions, they agree at the overlap and again commute. The three cases exhaust the
possible one-step forks, so local confluence holds.
What is omitted here is the precise definition of “overlap” and the technical treatment
of parallel reduction: when two left-hand sides overlap non-trivially, the right-hand side
of one must be substituted into the result of the other, and structural induction on
the resulting term is needed, that induction being well founded by strong termination.
The complete proof is in the original paper of Knuth and Bendix and in the textbook
treatment of Baader and Nipkow.
Theorem 3 states the most important methodological fact inside this framework: in a
strongly terminating system, the question “is there a unique reading” can be decided by
a machine in finitely many steps, and the objects it inspects are the finitely many critical
pairs generated by the pairwise overlaps of left-hand sides. The inspection involves no
semantics and requires no understanding of what the system is talking about.
9
3.5
Orthogonality and the independence of the two conditions:
Theorems 4 and 5
Theorem 4 (Confluence of orthogonal systems). If R is left-linear and has no critical
pair, then R is confluent, and this conclusion does not require strong termination.
Preserved meaning: the branch that holds under the hypothesis group of this subsection
(orthogonality, independence). Misreading: dropping the hypotheses and reading the
statement as unconditional.
Proof (sketch). For parallel reduction, in which several disjoint positions are reduced at
once, prove the diamond property: if t reduces in parallel to u and to v, then some w
is reached in parallel from both u and v. Left-linearity guarantees that a reduction does
not copy the variables it has to match, so parallel and sequential reduction commute;
the absence of critical pairs guarantees that two reductions never meet conflictually at
one position. Iterating the diamond gives confluence. Details are in the original paper of
Rosen.
Theorem 4 shows that confluence can hold independently of termination. This raises
a natural question: are the two conditions independent of each other? The answer is yes,
and all four combinations are realised on very small systems.
Theorem 5 (Independence of the two conditions). Strong termination and confluence
are logically independent over the class of finite rewrite systems: all four combinations of
truth values are realised by finite systems.
Preserved meaning: the branch that holds under the hypothesis group of this subsection.
Misreading: dropping the hypotheses and reading the statement as unconditional.
Proof. Four systems are given and verified one by one. (i) The one-rule system a →b
with a, b constants: there is no infinite reduction sequence, so it is strongly terminating;
a has the single reduct b and b is irreducible, so it is confluent. (ii) The system with rules
a →b and a →c: no infinite sequence, so strongly terminating; a has two irreducible
reducts b and c with no common reduct, so not confluent. (iii) The one-rule system a →a:
there is an infinite sequence, so not strongly terminating; the only reduct of a is a itself,
every two-step fork is trivially joinable, so confluent. (iv) The disjoint union of (ii) and
(iii), with rules a →b, a →c, d →d: disjoint union preserves the reduction behaviour of
each component, so the system is neither strongly terminating nor confluent. The four
systems exhaust the four combinations.
10
strongly terminating
and confluent
a
→
b
strongly terminating
and not confluent
a →b,
a →c
not strongly
terminating
and confluent
a
→
a
not strongly
terminating
and not confluent
a →b, a →c, d →d
confluence
strong termination
all four cells are inhabited by a finite system
Figure 3.1: The four cells of the termination–confluence plane, each inhabited by the minimal
system named in the cell.
Figure 3.1 places the four systems of Theorem 5 in the plane spanned by the two
conditions. The figure is the visual form of the independence: no implication runs from
one axis to the other.
Theorem 5 rules out the possibility of merging the two conditions into one. This
matters: if confluence implied termination, or termination implied confluence, then the
stability of meaning could be characterised by a single condition and the whole framework
would collapse into a triviality. Independence is what lets the two conditions do different
work: termination governs “whether there is a destination”, confluence governs “whether
the destination is unique”.
3.6
A real instance: normalisation of proofs
The framework so far is internally consistent at an abstract level, but a reader may
reasonably suspect that it is only a formal shell built for a metaphor. This subsection
gives a counterweight: in real mathematical practice the two conditions have been proved
to hold, and their holding corresponds exactly to what a mathematician means by “what
this proof says”.
Treat a proof in natural deduction as a term: a proof is a tree whose leaves are
hypotheses and whose nodes are applications of inference rules. The rules fall into two
classes: introduction rules bring a connective into the conclusion, elimination rules take it
out of the premises. When an application of an introduction rule is immediately followed
by an application of an elimination rule, a detour appears: one constructs A ∧B and
immediately extracts A, which does nothing mathematically. Deleting that detour is one
reduction step.
Theorem 6 (Normalisation of the implicational fragment). In natural deduction with
implication only, equivalently in the simply typed λ-calculus, the reduction relation gener-
ated by detour elimination is strongly terminating and confluent. Hence every proof has
a unique normal form.
Preserved meaning: the branch that holds under the hypothesis group of this subsection.
Misreading: dropping the hypotheses and reading the statement as unconditional.
11
Proof (sketch). Strong termination comes from the reducibility method of Tait: define by
induction on types a set of reducible terms, prove that every reducible term is strongly
terminating, then prove that every well-typed term is reducible. Confluence comes from
local confluence together with Theorem 2: a one-step fork can only occur at an overlap of
detours, and overlaps have three shapes (the conclusion of a detour used in two places at
once, a detour nested in the premise of another, a detour nested at its conclusion), each
of which is joined by one or two reductions. Strong termination being proved, Theorem 2
gives global confluence, and Theorem 1 gives uniqueness of the normal form.
The content of this theorem deserves comparison with the framework. A proof admits
infinitely many writings: the same reasoning may use different variable names, a different
order of hypotheses, and detours inserted at different places. By Theorem 6 all these
writings converge to one normal form after reduction.
The X that a mathematician
means when saying “this proof is really saying X” is that normal form. It is not some
mysterious content of the proof, but the structure that remains after all detours are
removed.
This also explains a working norm of mathematical writing: why “prove a lemma
and then use it” and “insert the content of the lemma directly into the main proof” are
regarded as the same proof. In the language of this paper the two writings differ by a
reducible detour; by Theorem 6 they have a common normal form.
The boundary of Theorem 6 must be stated. Once disjunction and the existential
quantifier are added, uniqueness of the normal form fails, because commuting conversions
produce several normal forms; once the law of excluded middle of classical logic is added,
naive detour elimination is no longer strongly terminating and one must pass to sequent
calculi or other techniques. These are substantive technical difficulties that this paper
cannot bypass. The claim is therefore only this: in one core fragment of mathematics
the two conditions have been rigorously proved; the paper does not claim that they hold
throughout mathematics.
Even so, the instance is enough to answer the objection that the framework is only a
metaphor. It shows that the two conditions do not come from philosophical imagination:
they are technical conditions that are proved and used in real proof systems.
The
philosophical use is an interpretation of those technical conditions, not the other way
round.
3.7
Summary
At this point the first layer of the account of certainty can be stated: an expression
has a determinate reading in a system exactly when the system is weakly normalising
and confluent; that reading is independent of the path exactly when the system is also
strongly terminating; and, under strong termination, the two conditions can be confirmed
by inspecting finitely many critical pairs.
4
The three boundaries of checkability
The results of Section 3 give an impression: since a unique reading can be confirmed by
inspecting finitely many critical pairs, “whether a system has a determinate meaning”
12
looks like a purely technical question. This section shows why the impression is wrong.
There are three boundaries, corresponding to three different negations: undecidable,
unprovable, undefinable.
4.1
First boundary: termination is undecidable
Theorem 7 (Undecidability of termination). There is no algorithm that decides, for an
arbitrary given finite rewrite system, whether it is strongly terminating.
Preserved meaning: a negative conclusion: under the stated conditions no such map or
procedure exists; it is not an assertion about the existence of an object. Misreading:
reading it as the proposition being false, or as the object not existing.
Proof. Reduce the halting problem to termination. Let M be a Turing machine and
w its input. Construct a rewrite system R whose symbols include tape symbols, state
symbols and a separator. Terms are configuration strings: finite strings in which exactly
one state symbol sits between two tape symbols, or at an end. For each transition rule
of M set a rewrite rule: if δ(q, a) = (q′, b, right), set qa →bq′; if δ(q, a) = (q′, b, left),
set cqa →q′cb for each tape symbol c. Every left-hand side contains exactly one state
symbol, so every reducible term contains a state symbol; and state symbols are produced
only by right-hand sides, so the reduction sequence starting from an initial configuration
is exactly the computation of M. When M halts no rule applies and the configuration is
a normal form; when M does not halt the reduction sequence is infinite.
Hence M halts on w if and only if R is strongly terminating. If an algorithm decid-
ing strong termination existed, applying it to R would decide whether M halts on w,
contradicting the undecidability of the halting problem.
Placing Theorem 7 beside Theorem 3 yields an asymmetry worth stating separately.
Under the hypothesis of strong termination, confluence is decidable: inspect the critical
pairs, and the critical pairs are determined by the pairwise overlaps of left-hand sides,
hence are finite in number. But strong termination itself is undecidable. In other words,
the inspection of stability always begins after one already knows that the system stops,
and “whether it stops” has no general inspection procedure, only case-by-case proofs.
The asymmetry is not a technical accident. It reflects a structural fact: termination is
a universal assertion about all reduction sequences, and its quantifier structure prevents
it from being exhausted by a finite inspection; confluence, under termination, can be
reduced to an assertion about finitely many local configurations, because termination
supplies the foothold for induction. Theorem 2 holds precisely because of that foothold.
4.2
Second boundary:
global termination may exceed the re-
sources of the system
Even if one abandons algorithms and turns to formal proofs, a boundary remains, and it
falls exactly on the seam between “global” and “local”.
Theorem 8 (The proof boundary of termination). There is a finite rewrite system R
such that (i) R is indeed strongly terminating; (ii) the statement “R is strongly terminat-
ing” is unprovable in Peano arithmetic; (iii) the statement becomes provable after adding
transfinite induction up to ε0 to Peano arithmetic.
13
Preserved meaning: the existence of the stated object under the given hypotheses; exis-
tence by itself carries neither constructibility nor uniqueness. Misreading: reading it as
explicitly constructible, computable or unique.
The source of the result is the Goodstein sequence. Take a natural number m, write
it in hereditary base 2 (the exponents themselves written in base 2, recursively), replace
every 2 by 3 and subtract one to get the next number; replace every 3 by 4 and subtract
one; and so on. The resulting sequence grows extremely fast but eventually reaches zero.
Encode the process as a rewrite system: the terms are the syntactic objects of hereditary
base representation and the rules perform “change the base and subtract one”.
The
reduction sequences of that system are exactly Goodstein sequences, hence it is strongly
terminating. Kirby and Paris proved that the universal statement “for every starting
value m the sequence terminates” is unprovable in Peano arithmetic and that its proof
strength is exactly the well-foundedness of ε0; for each concrete m the termination can
be verified step by step in Peano arithmetic.
Theorem 8 has a direct bearing on the framework. Section 3 says that the global
stability of a system can be confirmed by local inspection, but that holds only after the
system is known to terminate. Termination itself is a global assertion whose proof may
need inductive resources beyond those the system uses day to day. A situation therefore
arises in which every local step of the system can be inspected and every step has a
certificate of legitimacy, and yet the statement “this system eventually stops” cannot be
uttered with the tools of the system itself.
This is the precise shape of what the paper calls a boundary. It is not a mysterious
limit and not a failure of reason, but a gap at the level of quantifiers: a local assertion
is existential and can be redeemed item by item; a global assertion is universal and its
proof needs an induction principle the system may not possess.
4.3
Third boundary: truth cannot be defined inside the system
The third boundary lies one layer further in: it does not even concern termination, but
whether the word “true” can be used systematically at all.
Theorem 9 (Undefinability of truth). Let T be a consistent formal system able to rep-
resent all primitive recursive functions. Then there is no formula Tr(x) of T such that
for every sentence ψ, T ⊢Tr(⌜ψ⌝) ↔ψ, where ⌜ψ⌝is the Gödel code of ψ.
Preserved meaning: a negative conclusion: under the stated conditions no such map or
procedure exists; it is not an assertion about the existence of an object. Misreading:
reading it as the proposition being false, or as the object not existing.
Proof (sketch). By the diagonal lemma there is a sentence ψ with T ⊢ψ ↔¬Tr(⌜ψ⌝).
If Tr had the stated property, then T ⊢Tr(⌜ψ⌝) ↔ψ, hence T ⊢ψ ↔¬ψ. A consistent
system able to represent primitive recursive functions cannot prove a contradiction, so
no such Tr exists. The complete proof is in the original paper of Tarski.
Theorem 9 is often read as “truth cannot be formalised”, but that reading is too strong.
Its exact content is: a system cannot cover all of its own true sentences with a formula
of its own. In other words, “standing outside the system and looking at it” cannot be
occupied by a predicate inside the system. Any attempt to express “all the truths of this
system” inside the system fails on some sentence, and the mechanism of the failure can
be located exactly: that sentence says precisely “I am not covered by this predicate”.
14
The difference between Theorems 8 and 9 deserves emphasis. Theorem 8 says that the
proof of certain global properties needs resources beyond the system, while the conclusion
itself is true outside it. Theorem 9 says that certain global properties cannot be named
by the language of the system at all, whatever the resources. The former is a boundary of
resources, the latter a boundary of expression. Neither means that the system is defective;
they describe the logical distance between the positions “inside” and “global”.
4.4
Reading the three boundaries together
Put the three boundaries side by side and a clear pattern appears:
• Theorem 7 says that one of the stability conditions, termination, has no general
decision procedure, only case-by-case proofs;
• Theorem 8 says that even the case-by-case proof, in its global form, may need tools
beyond the inductive resources of the system itself;
• Theorem 9 says that the system cannot even name, with a formula of its own, the
set of its own true sentences.
Together they give the first substantive philosophical conclusion of the paper: a system
can confirm its local steps but cannot confirm its global properties in the same way. This
is not a pessimistic conclusion but a locating one. It says that the word “certainty” does
not mean the same thing on the local and on the global level: local certainty is the
certainty of a certificate, global certainty is the certainty of a proof, and in some cases
global certainty can be supplied only by resources outside the system.
This also explains why Theorem 3 matters so much. Its value lies exactly in pushing
as much as possible down to the local level: whatever can be inspected through critical
pairs does not have to rise to a global assertion. The more properties of a system can
be inspected locally, the less it has to face the three boundaries. Why mathematics is
privileged in this respect will emerge in Sections 5 and 6.
4.5
Beyond the boundaries: stability comes in degrees
The three boundaries concern “whether”; this subsection adds a layer of “how much”. The
layer is not part of the framework of Theorems 1–3, but it determines the practical value
of the framework and so needs separate statement.
Let R be strongly terminating. For a term t define its reduction height d(t) as the
supremum of the lengths of all reduction sequences starting at t. Strong termination
guarantees that the supremum is finite and satisfies the recursion
d(t) = 1 + max{ d(u) : t →u },
the maximum over the empty set being 0, so that d(t) = 0 when t is a normal form.
Proposition 2. If R is strongly terminating, then d is a well-defined everywhere-finite
function satisfying the recursion above.
Preserved meaning: the branch that holds under the hypothesis group of this subsection.
Misreading: dropping the hypothesis and reading the statement as unconditional.
15
Proof. Strong termination says the set of successors of t is well founded under →; trans-
finite recursion over a well-founded relation defines d, and well-foundedness guarantees
finiteness. The recursion is a direct rewriting of the definition.
The meaning of d is that it measures how many steps are needed, in the worst case, to
reach the meaning. Note that d is unrelated to the uniqueness of meaning: one and the
same normal form may be reached in three steps or in an astronomical number of steps,
and the normal form does not change. Meaning and cost are therefore two different things.
The distinction matters in practice, because a great deal of the difficulty in mathematics
lies not in “whether there is a unique reading” but in “how many steps that reading costs”.
The function d admits many growth profiles, and the most extreme deserves separate
mention.
Proposition 3. There is a finite rewrite system whose reduction height d grows faster
than any primitive recursive function.
Preserved meaning: the existence of the stated object under the given hypotheses; exis-
tence by itself carries neither constructibility nor uniqueness. Misreading: reading it as
explicitly constructible, computable or unique.
The standard source of this conclusion is the hierarchy argument: take the defining
equations of an Ackermann-type function as rewrite rules, and the reduction height climbs
the Ackermann hierarchy, while the Ackermann function is itself not primitive recursive.
The conclusion is of the same origin as Theorem 8: there the proof of termination exceeds
the strength of Peano arithmetic, here the number of steps needed for termination exceeds
the range of primitive recursive functions. Both are costs paid on the “global” side, only
measured differently.
Proposition 3 has a direct philosophical consequence: a system may have a unique
reading that cannot be obtained in practice. Such a system is stable in the sense of
this paper, but its stability does not help a cognitive agent, because the number of steps
needed to reach the normal form exceeds any tolerable resource. There is thus a gap
between “stable” and “usable”, and that gap is exactly the first item listed in Section 8 as
outstanding: replacing the qualitative condition by a resource condition.
The gap also explains why some results in mathematics, decidable in principle, still
require new ideas in practice. The existence of a decision procedure guarantees only that
the meaning can be obtained, not that it can be obtained affordably. When mathemati-
cians develop new methods they are often not establishing meaning but lowering the cost
of obtaining it. Inside the framework the distinction is clean: the former belongs to the
domain of Theorems 1–3, the latter to this subsection.
5
An arithmetic instance: confluence of the factorisa-
tion system
The preceding sections are abstract.
This section gives a concrete instance in which
confluence is exactly equivalent to a classical number-theoretic property, and in which its
failure is witnessed by a critical pair that can be checked by hand.
16
5.1
Construction of the factorisation system
Let K be a number field, OK its ring of integers, and N the norm of an element. Take as
terms the multisets of non-zero elements of OK, written in bracket form such as [α, β, γ];
a multiset means “the product of these elements, order disregarded”. An element of norm
greater than 1 is composite if it can be written as a product of two non-units each of
smaller norm, and irreducible otherwise.
The rules of the rewrite system RK are as follows: for every composite element α and
every factorisation α = βγ with β, γ non-units and Nβ, Nγ strictly smaller than Nα,
one rule
[α] −→[β, γ].
Rules apply in any multiset context, that is [α, rest] →[β, γ, rest]. The normal forms of
the system are exactly the multisets of irreducible elements.
5.2
Theorem 10
Theorem 10 (Confluence and unique factorisation). For the system RK above: (i) RK
is strongly terminating; (ii) RK is confluent if and only if OK is a unique factorisation
ring, if and only if the class number of K equals 1; (iii) when the class number exceeds
1, the failure of confluence is witnessed by an explicit pair of critical pairs.
Preserved meaning: the branch that holds under the hypothesis group of this section.
Misreading: dropping the hypotheses and reading the statement as unconditional.
Proof. (i) Take on multisets the multiset order induced by the norm: a multiset is smaller
than another if the latter is obtained from the former by replacing some element by finitely
many elements of strictly smaller norm. The multiset order on the natural numbers is
well founded. Each reduction step replaces α by β, γ with Nβ, Nγ strictly smaller than
Nα, so the multiset strictly decreases. A well-founded order admits no infinite descending
chain, hence the system is strongly terminating.
(ii) Suppose first that OK is a unique factorisation ring. Take any term [α1, . . . , αn]
and factor each αi into irreducibles. By unique factorisation the factorisation is unique
up to order and units, so the term has a unique normal form. Every term has only one
normal form, so any two reducts of a term share that normal form as common reduct
and confluence holds.
Conversely suppose RK confluent. Take a non-zero non-unit α with two irreducible
factorisations α = π1 · · · πm = σ1 · · · σk. The two factorisations give two normal forms
[π1, . . . , πm] and [σ1, . . . , σk] of the same term [α]. By confluence and the irreducibility of
normal forms the two normal forms coincide, so the two factorisations agree up to order
and units. Hence OK is a unique factorisation ring.
The last equivalence is classical: a Dedekind domain is a unique factorisation ring if
and only if its ideal class group is trivial, which for a ring of integers means class number
one.
(iii) Take K = Q(√−5), whose class number is 2. In OK,
6 = 2 · 3 = (1 +
√
−5)(1 −
√
−5).
All four factors are irreducible. The verification is as follows. The norm is N(a+b√−5) =
a2 + 5b2, so N(2) = 4, N(3) = 9 and N(1 ± √−5) = 6. If 2 factored as a product βγ of
two non-units, then Nβ · Nγ = 4 with both norms at least 2, so one norm would be 2;
17
but a2 + 5b2 = 2 has no integer solution (b = 0 gives a2 = 2; |b| ≥1 makes the left side
at least 5). Hence 2 is irreducible. Likewise 3 is irreducible, since a2 + 5b2 = 3 has no
solution either. If 1 + √−5 factored into two non-units, one factor would have norm 2 or
3, both impossible, so 1 ± √−5 are irreducible too.
The term [6] therefore has two reductions, one to [2, 3] and one to [1+√−5, 1−√−5].
Both results consist of irreducibles and hence are normal forms, and they are distinct (the
norms 4 and 9 against 6 and 6). They have no common reduct. The system is therefore
not confluent, and what witnesses this is exactly the critical pair formed by the rules
[6] →[2, 3] and [6] →[1 + √−5, 1 −√−5].
5.3
Three readings of the example
The first reading belongs to Theorem 1. Every term of the system has a normal form and
there is no infinite reduction, yet “6” has no unique reading. By Theorem 1 the meaning
of “6” does not exist in this system; what exists is two paths to different normal forms.
This is not because 6 has something mysterious about it, but because the system admits
two forks that cannot be eliminated.
The second reading belongs to Theorem 3. Confirming the failure needs only finite
objects: each normal form is a multiset of two irreducible elements, and the comparison
is immediate. The whole decision needs no global knowledge of the ring and no under-
standing of what the symbols denote. Checkability shows itself most clearly here: the
instability of a system can be witnessed completely by one pair of concrete finite objects.
The third reading belongs to Theorem 10 itself. The failure is not an isolated case but
a function of the class number, an invariant: the order of a finite group, a computable
integer. So “whether the factorisation system on this ring is confluent” reduces to “whether
a certain finite group is trivial”. Instability here has structure: it is not random failure
but a family of failures indexed by an algebraic invariant.
[6]
[2, 3]
[1 + √−5, 1 −√−5]
[6] →[2, 3]
[6] →[1 ± √−5]
no common reduct: the two normal forms are incomparable
K = Q(√−5), class number 2: the diamond does not close
Figure 5.1: The failure of confluence in Z[√−5]: one term, two irreducible normal forms, no
common reduct.
Figure 5.1 draws the failure. The upper node is the single term [6]; the two lower
nodes are the two normal forms. The dashed box marks the pair that has no common
reduct, which is exactly the obstruction that Theorem 3 would have to exclude.
18
5.4
A phenomenon worth separate mention
In the proof above the counterpart of unique factorisation is the uniqueness of ideal
factorisation. In a Dedekind domain the factorisation of ideals is always unique; the
ambiguity at the level of elements comes precisely from the failure of the condition “every
ideal is principal”. One and the same ring therefore exhibits different confluence at two
levels: at the level of ideals the system is confluent, at the level of elements it is not, and
the distance between the levels is measured by the class group.
The phenomenon has general significance. “Whether there is a unique reading” is not
a question about objects but a question about what is taken as a term. Take terms to
be elements: 6 has two readings. Take terms to be ideals: (6) has only one factorisation.
Neither choice is arbitrary: each corresponds to a complete theory that can be developed
independently, and the relation between the two theories can be stated precisely, the
ambiguity at the element level being exactly the failure of principality at the ideal level.
The phenomenon is also the answer to the charge of relativism. Someone may say:
since a different choice of terms gives a different answer, “unique reading” is merely a
product of convention. The charge confuses two things. The choice can be changed, but
the conclusion after the change is not arbitrary: once terms and rules are fixed, whether
the system is confluent is a question with a determinate answer, and that answer can be
witnessed by finite objects and indexed by invariants. What is relative is the choice of
framework, not the verdict inside a framework.
5.5
What the example does not show
To prevent over-generalisation, three points are stated explicitly.
First, the example does not show that mathematical objects do not exist. It shows
only that in one particular operating system the reading of a certain expression is not
unique. Whether the object denoted by that expression exists, and in what way, is not
asserted here.
Second, the example does not show that all of mathematics has the form of a fac-
torisation system. What is special about the factorisation system is that its rules “split
one element into two”, operations with a natural termination measure, the norm. Many
mathematical activities do not have this shape, for instance limit operations, the use of
the axiom of choice, the construction of infinite objects, and they cannot be brought
directly into the framework. The framework covers the part of mathematics in which
the reading is determined by simplification and unfolding; that part is large but not
everything.
Third, the example does not show that the class number is “a measure of truth”. The
class number measures the ambiguity of factorisation at the element level, nothing more.
Reading it as a metaphysical quantity is a use of Theorem 10 beyond its scope.
5.6
Why the factorisation system is the touchstone
One may ask whether the example of Section 5 is too special: an operation that splits
one element into two is, after all, a tiny class of mathematical activity. The question
deserves a direct answer, because the answer fixes the scope of the framework.
Mathematical activities in which a reading is determined by operations fall roughly
into three classes, of different difficulty.
The first is simplification: a complex expression is brought to a simple form, and the
19
measure is usually numerical (length, degree, norm). Termination is easiest to prove here,
because the measure is explicit. Factorisation systems belong to this class.
The second is unfolding: definitions are substituted layer by layer until only primitive
concepts remain. Termination is easy to prove here too, because definition chains are
finite and admit no cycles; confluence follows directly from “every symbol has only one
definition”. Most elementary mathematical derivation belongs here.
The third is elimination: a whole block of reasoning is deleted without changing the
conclusion, as in cut elimination in propositional logic, detour elimination in natural
deduction, or quantifier elimination in algebra. Termination is hardest here and often
needs a heavy tool such as a strong normalisation theorem; confluence does not always
hold either, because different orders of elimination may leave different normal forms.
Of the three, the first is the weakest. The paper deliberately takes the weakest class
as its touchstone, for this reason: if even the weakest class can fail to be confluent,
then failure of confluence is not a higher-order phenomenon but a general one that any
sufficiently rich system may meet. The numbers 6 and 21 of Section 5 are such witnesses:
their system has only the operation “split”, the measure is the norm, termination is visible
at a glance, and confluence still fails.
Conversely this draws a lower bound for the scope of the paper: systems not covered
even by the first class are not discussed. The third class is covered only in part, because
its termination proofs often need tools beyond the system itself, which falls exactly inside
the three boundaries of Section 4.
One may therefore say: the framework is complete for the first class, sufficient for the
second, and conditional for the third. The stratification is not an evasion of difficulty but
a placement of difficulty where it belongs; Sections 3 and 4 discuss exactly those places.
6
Two kinds of criteria
6.1
Definition of a criterion
Definition 6 (Criterion). A criterion is a three-valued map C : propositions →
{support, oppose, suspend} whose output is produced by a finite inspection procedure:
given a proposition and a body of submitted material, the procedure halts in finitely
many steps and outputs one of the three values.
The notion of a criterion is weaker than that of truth. It does not ask whether a
proposition is true, only whether a body of submitted material suffices to support it.
The weakening is necessary: only by separating “verdict” from “truth” can verdicts from
different domains be compared without presupposing that they share one concept of
truth.
Criteria divide into two classes according to the material the procedure reads.
A syntactic criterion reads only finite syntactic objects, certificates, and the procedure
is primitive recursive. The typical example is proof checking: given a formal proof and
a formal statement, check whether each step follows from earlier steps by a rule, and
whether the last step is the statement. The inspection needs no understanding of what
the symbols denote, only a comparison of shapes.
An empirical criterion reads a data set, and between the proposition and the data a
20
bridge is required that is not itself in the data: an instrument model, unit conventions,
background conditions, and the semantic correspondence “which physical quantity do
these data concern”. The bridge does not appear in the data; it is what must be added
when the data are read as a statement about something.
6.2
The structure of syntactic criteria
The behaviour of syntactic criteria follows directly from the preceding four sections and
needs no new theorem.
First, the verdict set of a syntactic criterion is semi-decidable: all provable propositions
can be enumerated one by one by a machine, because proofs can be enumerated and
checked one by one. This is compatible with the boundary of Theorem 7: semi-decidable
is not decidable.
Second, the “confluence” of a syntactic criterion has a definite form: when different
proof paths reach the same conclusion, their difference can be eliminated locally. In a
formal system the technical shape of this is normalisation and cut elimination: a block of
reasoning that introduces and immediately eliminates can be deleted without changing
the conclusion. In the spirit of Theorem 3, such elimination need be inspected only on
finitely many local configurations, not over the whole proof.
Third, a verdict of a syntactic criterion, once given, is not withdrawn. Once a propo-
sition is proved it becomes a normal form; later work cannot turn it into a non-normal
form. To withdraw it one can only change the system, that is, change the axioms or the
rules. This is the hinge of the section: the permanence of a mathematical verdict is not
because it is closer to some reality, but because the verdict is an existential assertion. Its
content is “there exists a certificate”, and a certificate of existence, once displayed, cannot
be cancelled by later work.
6.3
The conjunctive structure of empirical criteria
The empirical case is different. A physical test never tests an isolated proposition but
a conjunction: the proposition itself, the instrument model, the bridge assumptions,
the background conditions, and the credibility of the data.
Refutation falls on the
conjunction, and the refutation of a conjunction cannot locate which conjunct is false.
This is a commonplace, but a commonplace is not yet a clarification. Its precise form
follows.
Theorem 11 (Non-uniqueness of minimal correction sets). Let the conjunction consist
of n = 2m propositional variables p1, . . . , pn, and let observation give the constraints
e = {¬(p2i−1 ∧p2i) : i = 1, . . . , m}, that is, the observation excludes each pair being true
together. Call S ⊆{1, . . . , n} a correction set if, after deleting the conjuncts indexed by
S, the remaining propositions are compatible with e. Then: (i) the minimal correction
sets are exactly the 2m subsets taking exactly one element from each pair; (ii) these 2m
correction sets all have cardinality m, hence are also of minimum cardinality; (iii) any
two minimal correction sets are mutually incomparable.
Preserved meaning: the branch that holds under the hypothesis group of this subsection.
Misreading: dropping the hypotheses and reading the statement as unconditional.
Proof. (i) If S takes no element from some pair {2i −1, 2i}, both variables of that pair
remain and conflict with the clause ¬(p2i−1 ∧p2i), so the remainder is incompatible.
21
Conversely, if S takes exactly one element from each pair, construct a satisfying assign-
ment: in each pair set the deleted variable false and the remaining one true. Then every
clause has at least one false literal, all clauses are satisfied, and compatibility holds. The
correction sets are therefore exactly the sets taking one element from each pair, 2m in
number; “exactly one” gives minimality and mutual incomparability at once, which is (i),
(ii) and (iii).
Theorem 11 says: when observation refutes a conjunction of 2m hypotheses and the
observed constraints are exactly pairwise exclusions, the question “which item is wrong”
has 2m equally legitimate answers, each compatible with all the observations and each
incompatible with the others.
The model is of course a drastic simplification of a real physical test: real constraints
are not simple pairwise exclusions, hypotheses depend on one another, and prior proba-
bilities break the symmetry. But it captures one thing exactly: refutation cannot locate.
In real cases localisation is possible only through principles outside the observation:
simplicity, an ordering of correctability, independent calibration records of instruments,
or simply the judgement of the researcher. These principles are not in the data; they are
part of the verdict, not its object.
Table 6.1: The four minimal correction sets for m = 2, and what each implicates
Set
Deleted
Diagnosis
What the next step must
do
S1
h1, h3
the instrument is non-linear at the edge of its range, and
the sample is impure
recalibrate the instrument
and purify the sample
S2
h1, h4
the instrument is non-linear, and the temperature drifted
control the temperature
and check the range
S3
h2, h3
there is a systematic bias, and the sample is impure
trace the source of the
bias and purify the sample
S4
h2, h4
there is a systematic bias, and the temperature drifted
check the bias and the
temperature stability
Table 6.1 lists the four sets of the hand-computable instance of Section 6 for m = 2.
The four rows agree in cardinality and disagree in everything else: their experimental
designs, their time costs and their equipment are all different, and the observation itself
does not choose among them.
6.4
The precise meaning of “incommensurability”
The “split between mathematics and physics” can now be given a formulation that does
not appeal to disciplinary culture.
The verdict of a mathematical criterion can close inside one syntactic procedure:
display the certificate, check the certificate, stop.
After closure no additional choice
remains that is not determined by the material.
The verdict of an empirical criterion cannot close in the same way: by Theorem 11,
once observation refutes the conjunction there are always several mutually incompatible
correction schemes, and which one is chosen is not decided by the observation.
The
verdict therefore always holds “under a correction set”, not simpliciter.
The difference is not a difference of precision but of logical form. The content of a
mathematical verdict is an existential assertion, that a certificate exists; the content of
an empirical verdict is a choice, that a particular correction set has been selected. An
existential assertion, once redeemed, is redeemed permanently; a choice changes with the
22
correction set. This is why mathematics has theorems that last two thousand years while
physics has theories that hold only for a time: not because mathematics is truer, but
because the form of its verdict allows accumulation and the other form does not.
The same point explains a frequently misread phenomenon: the replacement of a
physical theory is often described as “the old theory was proved wrong”, but the more
accurate description is “the correction set on which the old theory depended was replaced”.
Newtonian mechanics still holds under its correction set; it is not wrong, it has merely
ceased to be the correction set selected. The distinction is not verbal: it determines in
what sense an old theory remains usable.
6.5
What the distinction is not
Three lines must be drawn, so that the distinction is not read as supporting what it does
not support.
First, it is not the rhetoric of “two cultures”. Theorem 11 is a combinatorial theorem
whose premise, the conjunctive structure, can be checked item by item: whether a con-
crete physical verdict really is a conjunction can be tested by listing its conjuncts. This
has nothing to do with talk about natural scientists and humanists failing to understand
each other.
Second, it does not claim that people in the two disciplines cannot communicate.
Communication is of course possible and happens constantly. Theorem 11 says that the
structure of the verdicts differs, not that people’s capacities differ. A mathematician can
perfectly well understand the structure of a physical verdict; he simply cannot confirm it
with a mathematical criterion.
Third, it does not claim that empirical criteria are inferior to syntactic ones. Quite
the opposite: an empirical criterion needs a correction set because it faces a world not
laid down by us; a syntactic criterion can close because it faces rules laid down by us.
The former pays the price of localisation and gains contact with the world; the latter
gains certainty at the price of speaking only about what it has laid down. This is not a
ranking but a division of labour.
6.6
The situation of cross-border arguments
With this framework, the situation “an argument uses mathematical derivation and phys-
ical intuition at once” can be described neutrally.
Suppose the premises of an argument contain at least one empirical item.
Then
the conclusion of the argument is unsettled under a mathematical criterion: what is
missing is not “rigour” but a concrete thing, a derivation certificate from the axioms to
the conclusion. At the same time the conclusion may gain support under an empirical
criterion: it may be compatible with existing data and yield testable predictions.
In the language of Theorem 1, the system in which the argument lives has not been
proved confluent. Note that “not proved confluent” and “not confluent” are different: the
former is an epistemic state, the latter a structural fact. A system may in fact be confluent
with nobody having proved it, and may be proved non-confluent while remaining useful; a
non-confluent system still yields correct local conclusions, only those conclusions depend
on the path.
Hence the attitude of the paper towards such work: do not ask whether it is “rigorous”,
since rigour is not an operational criterion; ask where its critical pairs are. If a concrete
23
fork can be pointed out, a step at which two equally legitimate derivations lead to different
conclusions, the argument has been located; if no critical pair can be listed, the charge of
“not rigorous” has no content. The attitude is both lenient and severe: it allows unfinished
work to exist, but requires it to exist in a locatable way.
6.7
A hand-computable instance
The model of Theorem 11 looks too formal and is easily read as an artificial pathology.
This subsection brings it down to a size that can be computed with paper and pencil, to
show that it is not pathological but ordinary.
Consider a measurement whose verdict depends on four hypotheses: h1 the instrument
response is linear within its range; h2 this measurement has no systematic bias; h3 the
sample is pure; h4 the ambient temperature is constant during the measurement. The
prediction of the measurement disagrees with observation, and the concrete shape of the
disagreement is: the data exclude the combination “linear and free of systematic bias”,
and exclude “pure sample and constant temperature”. The remaining combinations are
not excluded.
In the language of Theorem 11 the observation gives two constraints, ¬(h1 ∧h2) and
¬(h3 ∧h4). The minimal correction sets take exactly one element from each pair, four
in all: delete h1 and h3; delete h1 and h4; delete h2 and h3; delete h2 and h4. All four
are compatible with all observations, all have cardinality two, and no two contain one
another. This can be checked directly: delete one from each pair and the two remaining
hypotheses conflict with neither constraint.
The point is that the four schemes point to completely different next steps, as Ta-
ble 6.1 records. The experimental design, the time cost and the equipment differ, and
the observation does not choose among the four.
A frequently overlooked fact then follows: “the data decide the next step” is struc-
turally false. The data decide the boundary of the candidate set, not the order inside it.
The order comes from other principles: independent records of instrument calibration,
patterns of past failures, cost, or the judgement of the researcher. These principles may
be good or bad, but they are not in the data.
If the number of hypotheses rises to eight and the constraints to four, there are sixteen
minimal correction sets. The number grows exponentially in the number of constraints, a
fact given directly by Theorem 11 with no empirical parameter. This is why the section
states the result as a theorem and not as an observation: its growth law is structural, not
statistical, depending on the shape of the conjunction and not on the numerical values of
the data.
The instance also shows why the analysis is not a denigration of scientific practice.
Quite the opposite: precisely because the correction set is not unique, scientific work
needs instrument calibration, double-blind designs and independent replication. If the
data could locate the error by themselves, these institutions would be superfluous. Their
necessity comes from Theorem 11, not from the negligence of researchers.
6.8
Symmetric priors do not close the gap
A natural objection: Theorem 11 shows only that observation alone does not locate,
but scientific practice does not rely on observation alone, it also has prior probabilities.
Bayesian updating combines prior and likelihood into a posterior, and the posterior will
24
naturally order the correction sets. The objection is forceful, and it moves the question
exactly where it belongs.
Proposition 4 (Equal posteriors under a symmetric prior). In the model of Theorem 11,
if the prior is invariant under the permutation group generated by exchanges within pairs
and exchanges between pairs, and the likelihood depends only on whether the observed
constraints are satisfied, then the four minimal correction sets have equal posterior prob-
ability.
Preserved meaning: the branch that holds under the hypothesis group of this subsection.
Misreading: dropping the hypotheses and reading the statement as unconditional.
Proof. The group acts transitively on the four sets that take one element from each
pair: any two such sets can be exchanged by a composite of within-pair and between-
pair exchanges. The prior is invariant under the group, the likelihood depends only on
satisfaction of the constraints and the constraints are invariant under the group, so the
posterior is invariant too. An invariant function on a transitive action is constant, so the
four posteriors are equal.
The corollary is that statistics cannot break the symmetry. If the prior favours no side,
the posterior favours none either; the capacity to locate must come from an asymmetry
of the prior or from independent information outside the data. Bayesian updating does
not produce localisation, it only transmits it.
The corollary explains an arrangement in scientific practice that looks technical but
is structural: independent calibration is irreplaceable precisely because it supplies in-
formation outside the data, and that information is a new empirical test rather than
a declaration of prior.
To hand the task of localisation to the prior is to move the
responsibility of the verdict from the world back to the researcher; to hand it to calibration
keeps it on the side of the world. The former is perfectly legitimate mathematically,
the latter is methodologically closer to the requirement that a verdict be supported by
material.
Proposition 4 also limits the conclusion of this section. The paper does not claim that
empirical verdicts cannot be made, nor that scientific work lacks objectivity. It claims a
narrower proposition: the localising component of an empirical verdict cannot be supplied
by the very data being localised. The data decide the boundary of the candidate set,
localisation happens inside the boundary, and the order inside the boundary comes from
elsewhere. Elsewhere may be a prior, a calibration record, a theoretical constraint, or the
judgement of the researcher; whichever it is, it is not that body of data.
Put beside Section 6, the contrast that Section 7 will handle takes its full shape: the
localisation of a mathematical verdict depends on no “elsewhere”, because its candidate
set has a single element, the unique normal form. This is the simplest statement of the
difference between the two forms of criteria.
7
The place of several competing positions
The position of this paper needs comparison with existing positions to be located. This
section is not a literature review; for each position it states only what the paper accepts
and what it rejects in its core commitment.
25
7.1
Structuralism
A mainstream form of structuralism in contemporary philosophy of mathematics holds
that the objects of mathematics are not isolated individuals but positions in a network of
relations. On this view “3” is not a particular set but the third position in any structure
satisfying the arithmetic axioms, and the truth of a mathematical proposition is truth
about structural properties, not about a particular object.
The paper accepts the descriptive power of this view: treating mathematical objects
as positions does dissolve the pseudo-question “which set is 3”. But it rejects one implicit
commitment, that structure itself exists independently of cognitive activity. If structure
exists independently, the question “how do we reach the structure” reappears unchanged,
with “structure” substituted for “object”.
The paper’s treatment lowers the position of structure by one layer: positions are
not discovered but determined by operations. The position of an expression in a system
is its normal form; that position depends on no independent realm of structure, only
on the compatibility of rules. In the language of the paper, structuralism is right that
mathematics is about relations, but it does not say why relations are binding. The answer
is: relations are binding because in a confluent system, disobeying them loses the unique
reading.
7.2
Formalism and conventionalism
A strong version of formalism holds that the truth of a mathematical proposition is truth
only relative to an axiom system, that the choice of axioms is arbitrary, and that there
is therefore no cross-system dispute about truth values.
The paper’s reply is direct: once a system is given, many properties cease to be
arbitrary.
The example of Section 5 is clearest: on the ring of integers of Q(√−5),
whether the factorisation system is confluent depends on whether the class number of
the field is one; the class number is a determinate integer that does not change with the
researcher’s convention. Convention operates only in choosing the system; once chosen,
the structural properties of the system are objective.
The distinction can be put in one sentence: convention decides which system we talk
about, not what holds in that system. The error of formalism is not the emphasis on
convention but the extension of convention’s role from “choice” to “conclusion”.
7.3
Empiricism and fallibilism
Another position stresses the structural similarity between the development of mathe-
matics and empirical science: conjecture, counterexample, rewriting of definitions, re-
statement, a cycle that recurs throughout the history of mathematics. The case studies
of Lakatos are the strongest presentation of this position.
The paper accepts the description. The history of mathematics is indeed dynamic,
definitions are indeed rewritten under the pressure of counterexamples, and the scope of
theorems does indeed contract. There is no conflict with this position, because the paper
is not about the process of discovery but about the form of the verdict.
The difference lies at one concrete point: a refutation in mathematics, once it succeeds,
refutes a definite statement; in empirical science, by Theorem 11, refutation falls on a
conjunction and does not locate. A mathematical counterexample is a concrete object, a
counterexample number say, which can be displayed, checked and preserved permanently;
26
a physical anomaly is the failure of a conjunction, which can be attributed to several
different conjuncts. The former has the form of an existential assertion, the latter of a
choice. The difference does not vanish because mathematics also has a history.
The attitude to fallibilism is therefore: accept the historical description, reject the
confusion of forms. Mathematics does err, rewrite and withdraw; but it withdraws by
“changing the system” or “finding a critical pair”, not by “changing the correction set”.
7.4
The position of this paper
Collecting the comparisons, the position of the paper can be written as three propositions.
First, meaning is the normal form: an expression has meaning in an operating system
exactly when it reaches a unique normal form in that system.
Second, certainty is the conjunction of two conditions: the existence of a unique
normal form requires the system to be weakly normalising and confluent; requiring the
reading to be independent of the path requires in addition strong termination.
Third, objectivity comes from the objectivity of the conditions, not of the objects:
whether a system is confluent is a question with a determinate answer, and that answer
can be witnessed by finite objects, indexed by invariants and checked by a machine.
Mathematical objectivity therefore needs no independent realm of entities to support it.
All three are weak propositions. They do not commit to the existence of mathematical
objects, nor to their non-existence, nor to the reducibility of mathematics to syntactic
operations, nor to every mathematical activity having the form of rewriting. They commit
to one thing only: in the part of mathematics covered by the framework, certainty can
be located precisely in the structural conditions of the system.
The weakness is deliberate. The stronger a claim about the nature of mathematics, the
easier it is to overturn with one counterexample; and only a claim that can be overturned
deserves to be called a scholarly claim. The paper prefers a framework of limited coverage
that can be tested to an assertion of unlimited coverage that cannot.
8
Conclusion
8.1
Results
The paper reaches a conclusion that compresses into five items.
First, the determinate reading of an expression is equivalent to its reaching a unique
normal form in a weakly normalising and confluent operating system (Theorem 1). The
equivalence is two-way and presupposes neither the existence of objects nor the arbitrari-
ness of conventions.
Second, “whether there is a destination” and “whether the destination is unique”
are two independent conditions, and all four combinations are realisable (Theorem 5).
Certainty therefore cannot be characterised by a single condition. Adding the requirement
that every path reach the destination yields strong termination, a condition stronger than
weak normalisation (Proposition 1).
Third, uniqueness, under strong termination, can be inspected finitely: the objects of
inspection are the critical pairs generated by pairwise overlaps of left-hand sides, finite in
27
number (Theorems 2 and 3); and in a left-linear system without critical pairs uniqueness
holds even without termination (Theorem 4).
Fourth, the checkability has boundaries: termination has no general decision proce-
dure (Theorem 7); its global assertion may need proofs beyond the inductive resources of
the system (Theorem 8); and the truth of the system cannot even be named by its own
formulas (Theorem 9). These are an algorithmic boundary, a resource boundary and an
expressive boundary.
Fifth, the difference between mathematical and empirical criteria is not one of preci-
sion but of form: the former is a closable existential assertion, the latter a choice that
must be made by principles outside the observation. The difference is captured exactly
by a combinatorial theorem (Theorem 11): when observation refutes a conjunction,
the schemes that locate the error may number exponentially many and be mutually
incomparable.
8.2
Relation to the existing literature
The paper does not claim that any of the classical results above is new; the sources are
marked one by one so that a reader can verify them.
Theorem 2 belongs to the classical work of Newman; Theorem 3 to Knuth and Bendix,
with the complete technical treatment in the textbook of Baader and Nipkow; Theorem 4
to Rosen; the arithmetic content of Theorem 8 to Kirby and Paris, the Goodstein sequence
itself being an earlier construction; Theorem 9 to Tarski; the normalisation theorem
behind Theorem 6 to the monograph of Prawitz, of which only the conclusion is cited;
the algebraic part of Theorem 10, “class number one is equivalent to unique factorisation”,
to the classical theory of Dedekind domains; and the incompleteness phenomenon to the
original paper of Gödel.
Four items belong to this paper: the two-way characterisation of Theorem 1 together
with its universal-property formulation; the independence proof of Theorem 5 with its
four minimal systems; the reduction construction of Theorem 7; and the combinatorial
characterisation of Theorem 11. In addition, the observation of Section 5 that one ring
shows different confluence at two levels, and the formal separation of the two kinds of
criteria in Section 6, are interpretive claims of the paper rather than theorems.
Placed among existing discussions, the paper stands neither with platonism nor with
formalism. Its difference from the former is that it does not concede that mathematical
objects need an independent realm to carry them, because the determinacy of a reading
can be supplied entirely by relations among operations. Its difference from the latter is
that it does not concede that truth is a product of axiom choice, because once a system
is given, confluence is a structural fact with an objective answer, not something the
chooser decides. The position may be called structural conditionalism: the certainty of
mathematics comes from the structural conditions of operating systems, neither from the
independent existence of objects nor from the arbitrariness of conventions.
On the point that mathematical development is not the mechanical accumulation
of formal proofs, the paper agrees with Lakatos; its addition is that the dynamics of
conjecture and refutation can be examined under a more static structural condition:
refutation advances the subject because it reveals the non-confluence of the original
system, and the restoration of confluence, through rewriting definitions and restricting
scope, is exactly the elimination of critical pairs.
The question raised by Wigner, why mathematics is so effective in describing nature,
28
receives a weaker reading in this framework: the paper does not explain the effectiveness,
it only points out that the effectiveness presupposes that the two kinds of criteria can
coexist without cancelling each other. Mathematics gives closable verdicts, physics gives
verdicts under a correction set; the two cooperate precisely because they do not compete
for the same position.
8.3
Boundaries
The conclusion has four boundaries, stated one by one.
First, the paper does not solve the ontological question. A normal form is not an
object, and saying “meaning is the normal form” does not answer “what is a number”.
Any reading of the paper as a theory of mathematical objects goes beyond the text.
Second, the framework covers only the part of mathematics in which the reading is
determined by simplification and unfolding.
Limits, choice and infinite constructions
cannot be brought directly into term rewriting and need their own generalisations. The
paper does not claim that such generalisations do not exist, only that it has not made
them.
Third, the model of Theorem 11 is highly simplified: a real physical test does not
have pairwise exclusive constraints, hypotheses depend on one another, and priors break
the symmetry. The simplification suffices to display the structure of “refutation cannot
locate”, but not to yield any quantitative conclusion about concrete scientific practice.
Fourth, the paper evaluates no particular research programme.
The attitude of
Section 6, asking where the critical pairs are, is a methodological suggestion, not a
verdict. Under that suggestion the party being evaluated has the right to demand that
the evaluator point out the concrete fork, rather than accept a global judgement of “not
rigorous enough”.
8.4
Outstanding questions
Three directions deserve continuation; they are listed without development.
First, replacing syntactic conditions by resource conditions. The two conditions are
qualitative: a unique normal form exists or does not. Mathematical practice has a further
quantitative layer: how many steps the normal form costs, how long the certificate is.
That layer requires combining rewriting systems with computational complexity, which
the paper has not done.
Second, handling non-well-founded systems.
All conclusions here rest on well-
foundedness, termination or at least weak normalisation. Circular definitions, mutual
recursion and infinite terms are equally common in mathematics, and they need different
treatment that the framework does not cover.
Third, formalising the empirical criterion to the point of being refutable. Theorem 11
is only a first step: it shows the existence and the number of correction sets but gives no
principle for comparing them. Only if principles such as simplicity and correctability can
be written in checkable form can the analysis of Section 6 acquire quantitative content.
8.5
Three refutable predictions
A framework that cannot be overturned by concrete cases has value only at the rhetorical
level. This subsection lists three directly testable predictions and states what kind of case
29
would overturn each.
First, on cross-border arguments. If a concrete fork is pointed out in an argument
that uses mathematical derivation and empirical premises at once, then the repair of that
argument should concentrate at the indicated place, and the rest should need no change.
To overturn the prediction one case suffices: a repair that must touch several places, with
no account of why those places are implicated by the same fork.
Second, on apparent paradoxes. If a mathematical argument has two equally legiti-
mate derivations with different conclusions, then at least one of them uses an undeclared
condition, some premise that is taken for granted but not written into the list of hypothe-
ses. To overturn the prediction one counterexample suffices: two derivations with identical
hypothesis lists, all steps legitimate, and different conclusions. Such a counterexample,
if it existed, would be a genuine paradox and not merely bad bookkeeping.
Third, on how empirical disputes end.
If an empirical dispute is finally settled,
what settles it is generally not more data of the same kind but an independent piece
of information that breaks the symmetry: a new experiment, an independent calibration,
or an external constraint from theory. To overturn the prediction one historical case
suffices: a dispute localised purely by accumulating data of the same kind, with no new
independent information introduced.
The common point of the three predictions is that each turns an abstract claim into
a question that can be checked against concrete cases. That is exactly the form required
by the methodology of Section 1. They may all be overturned, and that would be a
substantive failure of the framework rather than a flaw of phrasing.
The recomputation files, the reading ledger and the hashes of this paper are collected
in Appendix F: each row of Table F.1 corresponds to one numbered statement above,
and Table F.2 gives the first twelve digits of the SHA256 of the two files. An assertion
that does not enter the table is outside the scope of recomputation and is not supported
by the recomputation result.
30
Ledger and consistency check
The ledger is ordered as the text, and the label takes only one of the three values proved,
measured, programme. The number of rows of Table 8.1 equals the number of numbered
theorems, propositions, lemmas, corollaries, conjectures, problems and observations in
the text; a row in the ledger without a statement in the text, or a statement in the text
without a row, counts as a defect.
Table 8.1: Ledger
No.
Statement
Label
Section
Scope
Thm 1
A finite rewrite system has a meaning map iff it
is weakly normalising and confluent; then the
map is unique and universal.
proved
existence and
uniqueness of
meaning
two-way equivalence;
either direction alone is
only a one-sided
implication
Prop 1
Strong termination implies weak normalisation
and not conversely; under the two conditions,
strong termination iff every strategy reaches the
meaning.
proved
the place of strong
termination
one-way implication
plus an equivalence;
weak normalisation is
not a synonym of
strong termination
Thm 2
Under strong termination, confluence is
equivalent to local confluence.
proved
the local criterion
two-way equivalence;
either direction alone is
one-sided
Thm 3
Under strong termination, confluence is
equivalent to the joinability of every critical pair.
proved
finite inspection
two-way equivalence;
the criterion inspects
left-hand sides only
Thm 4
Left-linear and without critical pairs implies
confluent, without requiring termination.
proved
orthogonality and
independence
holds under the
orthogonality
hypothesis only
Thm 5
Strong termination and confluence are logically
independent; four finite systems realise the four
combinations.
proved
orthogonality and
independence
existence of four
witnesses; not a claim
about larger classes
Thm 6
In implicational natural deduction, detour
elimination is strongly terminating and
confluent, so the normal form is unique.
proved
a real instance
restricted to the
implicational fragment
Thm 7
No algorithm decides strong termination for an
arbitrary finite rewrite system.
proved
first boundary
negative conclusion: no
such procedure exists
Thm 8
There is a strongly terminating system whose
termination is unprovable in Peano arithmetic
and provable with induction up to ε0.
proved
second boundary
existence, with no claim
of constructibility of
the proof
Thm 9
In a consistent system representing primitive
recursive functions, truth is not definable by a
formula of the system.
proved
third boundary
negative conclusion: no
such formula exists
Prop 2
Under strong termination the reduction height is
well defined, everywhere finite and satisfies the
recursion.
proved
beyond the
boundaries
holds under strong
termination only
Prop 3
There is a finite system whose reduction height
grows faster than any primitive recursive
function.
proved
beyond the
boundaries
existence, with no
explicit construction
Thm 10
The factorisation system is strongly terminating;
confluence is equivalent to unique factorisation
and to class number one; failure has an explicit
critical pair.
proved
arithmetic instance
the three clauses
together
Thm 11
When observation refutes a 2m-fold conjunction
by pairwise exclusions, the minimal correction
sets are 2m in number, all of cardinality m,
mutually incomparable.
proved
conjunctive
structure
holds for the stated
constraint shape only
Prop 4
Under a symmetric prior and a likelihood
depending only on constraint satisfaction, the
minimal correction sets have equal posterior.
proved
symmetric priors
the claim is confined to
m = 2, that is, four sets
Prop 5
With n rules whose left-hand sides contain at
most k symbols, the number of critical pairs is
at most n2k.
proved
appendix: scale of
inspection
a counting bound only,
neither tight nor
constructive
31
Table 8.2: Consistency check
Item
How it is checked
Passing criterion
Result
term uniformity
full-text search of the proper
names
each proper name is given a meaning only at its
first definition or in the symbol list of Appendix A
pass
label completeness
extract the last label of every
numbered statement
exactly one label family per statement
pass
scope line
complete
compare each statement with the
line after it, then align the cell of
Table 8.1 word by word with
that paragraph
one line of preservation and misreading after each
statement, and the cell identical to the paragraph
pass
ledger coverage
compare the numbered
statements with the rows of
Table 8.1, first by count, then by
statement summary and scope
cell
equal counts, each summary pointing to the first
sentence of the statement, each scope cell identical;
equal counts alone do not pass
pass
citation
reachability
extract the references to
appendix numbers
every reference has a matching entry in the
appendix
pass
forbidden wording
search for theorem-like
statements without a label
zero hits
pass
appendix
arithmetic
recompute the supplementary
derivations of Appendix C and
the computations of Appendix E
cell by cell against the closed
forms of the text
every cell agrees with the closed form, error zero
pass
Table 8.3: Recomputation files
File
Content
SHA256, first twelve
recheck-QH0C.py
the recomputation script of this paper
E969DA625E53
readings-QH0C.csv
the reading ledger of this paper
A77025AA89F5
Table 8.1 has 16 rows: 16 proved, 0 measured, 0 programme. The seven items of
Table 8.2 were checked one by one on the final file, and the result column records only
pass or fail, not a degree; the two items of ledger coverage and appendix arithmetic check
content rather than counts. The two files of Table 8.3 are submitted with the paper, are
pure standard-library implementations, and a last line of ALL PASS means they pass.
Falsification and correction record
Each line of this record has three parts: the original idea, the way it was falsified,
and where the asset went. Only ideas actually overturned or narrowed are registered;
conclusions that held are not listed here.
This round of recomputation registered no overturned idea; the line is written by the
construction script in the absence of a record and asserts nothing.
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
32
References
[1] Baader, Franz, and Tobias Nipkow. 1998. Term Rewriting and All That. Cambridge:
Cambridge University Press.
[2] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica
und verwandter Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[3] Ireland, Kenneth, and Michael Rosen. 1990. A Classical Introduction to Modern
Number Theory. 2nd ed. New York: Springer.
[4] Kirby, Laurie, and Jeff Paris. 1982. “Accessible Independence Results for Peano
Arithmetic.” Bulletin of the London Mathematical Society 14 (4): 285–293.
[5] Knuth, Donald E., and Peter B. Bendix. 1970. “Simple Word Problems in Universal
Algebras.” In Computational Problems in Abstract Algebra, edited by John Leech,
263–297. Oxford: Pergamon Press.
[6] Lakatos, Imre. 1976. Proofs and Refutations: The Logic of Mathematical Discovery.
Cambridge: Cambridge University Press.
[7] Newman, Maxwell H. A. 1942. “On Theories with a Combinatorial Definition of
‘Equivalence’.” Annals of Mathematics 43 (2): 223–243.
[8] Prawitz, Dag. 1965. Natural Deduction:
A Proof-Theoretical Study. Stockholm:
Almqvist & Wiksell.
[9] Rosen, Barry K. 1973. “Tree-Manipulating Systems and Church-Rosser Theorems.”
Journal of the ACM 20 (1): 160–187.
[10] Tarski, Alfred. 1956. “The Concept of Truth in Formalized Languages.” In Logic,
Semantics, Metamathematics, 152–278. Oxford: Clarendon Press.
[11] Wigner, Eugene P. 1960. “The Unreasonable Effectiveness of Mathematics in the
Natural Sciences.” Communications on Pure and Applied Mathematics 13 (1): 1–14.
[12] Huet, Gérard. 1980. “Confluent Reductions: Abstract Properties and Applications
to Term Rewriting Systems.” Journal of the ACM 27 (4): 797–821.
[13] Terese. 2003. Term Rewriting Systems. Cambridge: Cambridge University Press.
Preceding volumes of this series, with permanent identifiers:
[14] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 0A; The Fibre Structure
of Conditional Evidence — Cartesian Lifting, Ordinal Depth, and Linear Non-
Vacuity. Zenodo.
https://doi.org/10.5281/zenodo.25110347
[15] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 0B; The Arithmetic Hi-
erarchy of Evidence Spectra — 0′-Computable Moduli, Priority Constructions, and
Degree Invariants of Recoding. Zenodo.
https://doi.org/10.5281/zenodo.25110518
33
[16] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 1; Millennium Problems
under Three-Layer Review — Criterion Operationalisation, Jurisdictional Adjudica-
tion, and Conditions for Lifting Suspension. Zenodo.
https://doi.org/10.5281/zenodo.24519634
[17] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 2; Grammar Preserva-
tion and Semantic Suspension — The Jurisdictional Boundary of Verifiability Con-
straints. Zenodo.
https://doi.org/10.5281/zenodo.24519720
[18] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries — Certificate Types, Polarity Asymmetry,
and Coding Obstruction. Zenodo.
https://doi.org/10.5281/zenodo.24519825
[19] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 4; The Physical Status
of Nondeterminism — Quantifier Semantics, Resource Criteria, and the Model-
Dependence of Complexity-Class Reconstruction. Zenodo.
https://doi.org/10.5281/zenodo.24546549
[20] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 5; The Exchange Rate
of Truncation — The Arithmetic Hierarchy of Limit Decidability and Convergence-
Modulus Certificates. Zenodo.
https://doi.org/10.5281/zenodo.24546640
[21] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs —
From Predicate Separation to Reading-Bandwidth Rigidity. Zenodo.
https://doi.org/10.5281/zenodo.24546785
[22] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 7; Computable Zeta
Function and Zero Enumeration — Certified Computation, Completeness of the
Refutation Channel, and the Trivialization of Measure-Theoretic Characterizations.
Zenodo.
https://doi.org/10.5281/zenodo.24549859
[23] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 8; The Limits of Finite
Verification — One-Sided Channels, Tail Violations, and Error Closure. Zenodo.
https://doi.org/10.5281/zenodo.24551994
[24] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 9; The Suspension State
Machine — Decision Layers, Registration Discipline, and Reliability Criteria for Cost
Estimates. Zenodo.
https://doi.org/10.5281/zenodo.24552561
[25] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 10; The Trust Surface —
How Reproducible Verification Decouples the Scale of Trust from the Scale of Proof.
Zenodo.
https://doi.org/10.5281/zenodo.24574626
34
[26] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 11; The Structure Func-
tion of Proof Texts — Understanding Debt, Coverage Certificates, and One-Sided
Unboundedness. Zenodo.
https://doi.org/10.5281/zenodo.24574775
[27] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 12; Statement Alignment
— Dense Failure Theorems and Evidence Stratification for Cross-Language Corre-
spondence. Zenodo.
https://doi.org/10.5281/zenodo.24574949
[28] Zhou, Changzheng, and Zhou Ziqing. Semantic Grounding 13; The Trust Surface as
a Computational Base — Five-Fold Minimality of Consistent Covering Families, the
Hierarchy of Understanding Debt, and the Density of Alignment Failure. Zenodo.
https://doi.org/10.5281/zenodo.25110613
A
Symbols and terminology
T: the set of terms generated by the signature Σ and the variable set V . σ: a substitution.
C[·]: a context.
→: the rewrite relation; →∗: its reflexive transitive closure; ↔∗: its symmetric
transitive closure, that is, convertibility.
Normal form: a term containing no reducible subterm. Weakly normalising: every
term has a normal form. Strongly terminating: there is no infinite reduction sequence.
Locally confluent: one-step forks are joinable. Confluent: forks of arbitrary length are
joinable. Orthogonal: left-linear and without critical pair.
Critical pair: the pair to be inspected that arises at an overlap, when the left-hand
sides of two rules overlap non-trivially.
Meaning map J·K: a map that is total and single-valued, takes values in normal forms,
and satisfies t →∗JtK.
OK: the ring of integers of a number field K. N: the norm of an element. Class
number: the order of the ideal class group.
B
The theorems and propositions at a glance
Theorem 1: a meaning map exists and is unique exactly when the system is weakly
normalising and confluent; it then has the universal property.
Proposition 1: strong termination implies weak normalisation, not conversely; under
weak normalisation and confluence, strong termination is equivalent to “every strategy
reaches the value of the meaning map”.
Theorem 2: under strong termination, confluence is equivalent to local confluence.
Theorem 3: under strong termination, confluence is equivalent to the joinability of all
critical pairs.
Theorem 4: left-linear and without critical pair implies confluent, with no requirement
of strong termination.
35
Theorem 5: strong termination and confluence are logically independent on finite
rewrite systems, and all four combinations are realisable.
Theorem 6: in implicational natural deduction, detour elimination is strongly termi-
nating and confluent, so every proof has a unique normal form.
Theorem 7: there is no algorithm deciding strong termination.
Theorem 8: there is a strongly terminating system whose termination is unprovable
in Peano arithmetic and provable after adding induction up to ε0.
Theorem 9: no consistent system representing primitive recursive functions defines its
own truth by a formula of its own.
Theorem 10: the factorisation system on a ring of integers is strongly terminating;
confluence is equivalent to unique factorisation and to class number one; when the class
number exceeds one an explicit critical pair witnesses the failure.
Theorem 11: when observation refutes a 2m-fold conjunction, the minimal correction
sets are exactly 2m, all of cardinality m, mutually incomparable.
C
The structure of the checking procedure
The checkability of Theorem 3 can be written as a definite procedure; its structure is
given here without code.
Step one, list the rule set. For each rule record the tree shape of its left-hand side.
Step two, enumerate overlaps.
For every two rules, possibly the same one twice,
enumerate the non-variable subterm positions of one left-hand side inside the other and
compute the unifier. Unification is decidable: traverse the two trees in step, recording
bindings at variables and failing at distinct function symbols. The unifier obtained is the
pair of reducts of a critical pair.
Step three, for each critical pair check whether the two sides are joinable. In a strongly
terminating system this is decided by whether the two normal forms are equal, and the
normal form may be computed by any strategy, because strong termination guarantees
strategy-independence.
Step four, output. If all critical pairs are joinable the system is confluent; otherwise
the first non-joinable pair is returned as the counterexample.
The total cost of the procedure is fixed by the number of rules and the size of left-
hand sides, and is independent of the length of reductions. This is the whole content of
what the paper calls checkability: it contains no semantic judgement and no assumption
about what the system is talking about. Its only cost is that step three requires strong
termination to hold already, and by Theorem 7 that cannot be confirmed by the same
procedure, only proved separately.
Proposition 5 (An upper bound on the scale of inspection). If a system has n rules
whose left-hand sides contain at most k symbols each, then the number of critical pairs is
at most n2k.
Preserved meaning: a counting bound: only the order of magnitude of the number is
given, not the construction or the location of the critical pairs. Misreading: reading it as
an invitation to list all critical pairs, or as a claim that the bound is tight.
Proof. A critical pair is determined by three data: the first rule, the second rule, and the
position of a non-variable subterm of the first left-hand side inside the second. There are
36
at most n2 ordered pairs of rules and at most k subterm positions in the second left-hand
side, so there are at most n2k critical pairs.
The bound shows that the scale of the inspection is polynomial in the number of rules
and the size of left-hand sides, not a function of the length of reductions. A system may
have infinitely many reachable terms and yet only finitely many local configurations to
inspect. This is exactly why Theorem 3 is powerful: it compresses a property of infinitely
many terms into a property of finitely many configurations.
D
On the four counterexample systems
The verification of the four systems of Theorem 5 is direct; a note on method is added
so that no reader suspects unwritten steps.
To decide strong termination, the cheapest way is to exhibit a measure into the natural
numbers that strictly decreases at every step. For the one-rule system a →b take the
number of occurrences of a; for a →a no measure can strictly decrease, and this is exactly
why it is not strongly terminating: not that no measure has been found, but that no such
measure exists, because the term before and after a step is the same.
To decide confluence, the cheapest way is to list all one-step forks. In a system with
a single constant symbol a fork can only come from two available rules at the same term,
so the fork of a →b and a →c cannot be eliminated, while the single fork of a →a is
trivially eliminated.
Neither method needs information beyond the system itself. This again shows that
in a sufficiently small system stability can be seen through completely; difficulty appears
only when the system grows, when termination can no longer be guaranteed by an explicit
measure.
E
Two supplementary computations for Section 5
So that the counterexample of Theorem 10 is not an isolated case, two computations that
can be checked directly are added.
The first is a second family of failures in the same field. In Z[√−5] one also has
21 = 3 · 7 = (1 + 2
√
−5)(1 −2
√
−5).
All four factors are irreducible: the irreducibility of 3 and 7 follows as in Section 5, noting
only that a2 + 5b2 = 3 and a2 + 5b2 = 7 have no integer solutions (for the former, b = 0
gives a2 = 3 and b̸ = 0 makes the left side at least 5; for the latter, b = 0 gives a2 = 7,
|b| = 1 gives a2 = 2, and |b| ≥2 makes the left side at least 20); the norm of 1 ± 2√−5
is 21, so a factorisation would need a factor of norm 3 or 7, neither of which exists.
Hence 21 also has two distinct irreducible factorisations, and the critical pair it yields
is independent of the pair for 6. The existence of two counterexamples shows that the
failure is a property of the whole ring, not an accident of one number.
The second is that the structure of the class group can be seen directly. Consider the
ideal P = (2, 1 + √−5) in Z[√−5], of norm 2. If P were principal, generated by α, then
α would have norm 2, but a2 + 5b2 = 2 has no integer solution, so P is not principal.
37
Compute the square of P. By definition P 2 is generated by 4, 2(1+√−5) = 2+2√−5
and (1+√−5)2 = −4+2√−5. All three generators are divisible by 2, so P 2 ⊆(2); on the
other hand (2 + 2√−5) −(−4 + 2√−5) = 6 and 6 −4 = 2, so 2 ∈P 2, that is (2) ⊆P 2.
With both inclusions, P 2 = (2), which says that the order of P in the class group is
exactly 2.
The class group therefore contains an element of order two and has order at least
two; the class number of the field is exactly two, so the class group is the cyclic group of
order two. The computation brings an abstract invariant down to a concrete ideal: the
ambiguity of factorisation at the element level, the double factorisation of 6 and of 21,
and the cyclic structure of order two at the ideal level are two faces of one failure.
Neither supplement changes the statement of Theorem 10; both supply support that
can be checked by hand.
A reader who doubts any equality may verify it through
the norm, and the verification itself is an instance of a confluence check: if two norm
computations gave different results, some substitution would be illegitimate.
F
Recomputation files, readings and hashes
Three recomputable materials are submitted with the paper:
the script recheck-
QH0C.py, the reading ledger readings-QH0C.csv, and the correspondence of readings
to theorems in Table F.1. All three are pure standard-library implementations, and a
last line of ALL PASS from the script is the pass signal; every row of the reading ledger
names the theorem it corresponds to, and a reading with no corresponding theorem is
not entered.
The reference system used by the recomputation files is called S2; its definition is given
here so that the reading column does not cite an object absent from the text. Alphabet
{a, b}, two rules, a →b and b →c. The symbol c is not in the alphabet: it is an auxiliary
symbol produced by reduction and marking termination, written but never rewritten, so
it does not enlarge the system. S2 is strongly terminating, since each step replaces an a
or a b by a c, the number of a and b each dropping by one and the number of c rising
by one, so the word length is fixed and the number of reducible letters strictly decreases,
whence no infinite reduction sequence. S2 is confluent, since any word reduces to a word
consisting only of c, which is never rewritten, the length being preserved, so the normal
form is unique. All {a, b}-words of length one to eight, 2 + 4 + 8 + · · · + 256 = 510 in
number, were reduced one by one to the end, and all 510 reached one normal form each,
without exception.
38
Table F.1: Readings and their theorems
Reading
Value
Theorem
How to read it
bound on
critical pairs
15 pairs over the four systems, 0
above the bound; maximum ratio
1.00
Prop 5 /
Thm 3
n2k holds system by system; critical pairs
come from pairwise overlaps of left-hand sides
and are finite in number
critical-pair
criterion
3 bounded decidable systems, 0
disagreements with confluence
Thm 3
over the full enumeration with bounded steps
and word length at most 7 the two criteria
agree system by system
four
combinations
realised
4 of 4 (terminating and confluent;
terminating and not;
non-terminating and confluent;
neither)
Thm 5
the four minimal systems fall in the four
quadrants, read off by bounded search
count of
minimal
correction sets
n = 4 →4, n = 8 →16; cardinality
agreement and antichain 2 of 2
Thm 11
2m sets, each of cardinality m, mutually
incomparable, checked by enumeration
posterior under
a symmetric
prior
for n = 4, 8, 16 the range of
posteriors is 0.0 × 100
Prop 4
the assertion of the proposition is confined to
m = 2; the cases n = 8, 16 recompute the
same argument and show that permutation
invariance does not fail in higher dimension
rate of unique
normal forms
510/510 = 1.0000
Thm 1
S2 as defined at the head of this appendix
gives exactly one normal form to each of the
510 {a, b}-words of length one to eight
Table F.2: Hashes of the recomputation files
File
Content
SHA256, first twelve
recheck-QH0C.py
the recomputation script of this paper
E969DA625E53
readings-QH0C.csv
the reading ledger of this paper
A77025AA89F5
The hashes are the first twelve digits of SHA256; changing one character changes
them, so they serve to check that the delivered file and the recomputation file are one
version. The values of Table F.1 are produced by running the script, not filled in by
hand; an assertion the script does not cover does not appear in the table.
G
Revision record
This appendix registers the actual changes made to the text in this round. Each row
corresponds to one change: the location column gives the section and the object, the
treatment column gives the new wording, and the basis column gives the arithmetic or
the counterexample on which the change rests. No row is left empty for an absent change,
and “checked, unchanged” is not mixed into the table.
39
Table G.1: Revision record
No.
Location
Problem
Treatment
Basis
R-01
abstract
said a meaning map exists iff
strongly terminating and
confluent, contradicting
Theorem 1
changed to weakly
normalising and
confluent
strong termination is only
sufficient for weak normalisation
R-02
order of the
sections of
Section 3
subsection 3.6 stood after the
summary 3.7
the whole block moved
before 3.7, eleven
elements
order of sections
R-03
scope line of
Proposition 1
template placeholder not
replaced
rewritten as “one-way
implication together
with an equivalence”,
with the misreading
named
placeholder left unfilled
R-04
proof of
Theorem 2
said “local confluence
obviously implies”
changed to “directly
implies”
the word “obviously” is banned
R-05
four places
from
Theorem 6
“proof outline”
renamed “proof
(sketch)”
house style
R-06
Theorems 10
and 11
the label and the scope line
sat between (i) and (ii)(iii)
moved after (iii)
the label must cover the whole
statement
R-07
Theorems 6 to
11 throughout
Theorem 11 stood physically
between 5 and 6, reading
order 1,2,3,4,5,11,6,. . .
renumbered by physical
order, Theorem 11
becoming 6 and the rest
shifting, all
cross-references and the
appendix list updated
numbering must follow reading
order
R-08
ledger row for
Proposition 1
the scope line had changed
while the ledger kept the old
template
ledger cell aligned word
by word with the text
a ledger that checks existence
but not content is a false pass
R-09
head of
Appendix F
and Table F.1
the reading column cited S2,
undefined in the text
added the definition of
S2, declared c auxiliary
and outside the
alphabet, restated
termination as decrease
of reducible letters
a reading may cite only objects
defined in the text
R-10
Proposition 5
and the ledger
no label and no scope line,
and absent from the ledger, so
coverage passed falsely
added the label and the
scope line, added a
ledger row, sixteen in
all
the ledger must cover every
numbered statement
R-11
Section 8
a half-width semicolon after
the two theorem numbers
changed to a full-width
semicolon
house style
R-12
head of
Appendix F
and Table F.1
S2 declared alphabet {a, b}
while its rules contain b →c,
and the termination argument
used the order a < b < c;
three incompatible
conventions
c declared auxiliary,
written but not
rewritten, outside the
alphabet; termination
restated as decrease of
reducible letters; the
word list fixed as all
{a, b}-words
every symbol and every count in
a definition must have an owner
Twelve rows. Each corresponds to one actual change in the text; the basis column
gives the arithmetic relation or the counterexample on which the change rests, not a
reference.
40
