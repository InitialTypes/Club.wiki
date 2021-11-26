# On Consistency, Models, and Normalization for Intuitionistic Propositional Logic (IPL)

### With Application to Normalization for the Simply-Typed Lambda Calculus (STLC)

*by Andreas Abel*

## Abstract

TL;DR _We demonstrate normalization-by-evaluation (NbE) for STLC, i.e.,
how to get a normalization function from an implementation of a Kripke
model for IPL in Agda._

The discipline of logic, in its foundational flavor, is concerned with
formalizing reasoning, by identifying a formal language of
_propositions_ and a set of _inference rules_ that allow us to prove
propositions.  Thus formed _logical systems_ should enjoy certain
properties; their study is often referred to as _meta-theory_.  Of
utmost importance is the property of _consistency_, stating that not
every proposition is provable.

We shall focus on the logical system of _intuitionistic propositional
logic_ (IPL) where propositions are constructed from propositional
variables _P_ and the atomic proposition _⊤_ (truth) and _⊥_
(falsity/absurdity) via the logical connectives _∧_ (conjunction), _∨_
(disjunction) and _⇒_ (implication).  Consistency there means that
absurdity _⊥_ is unprovable.

A direct stab at consistency for IPL, by analysing all potential
proofs of _⊥_, must unfortunately fail.  For instance, a potential
proof could conclude by the _modus ponens_ rule, given proofs of _A ⇒
⊥_ and _A_ for some proposition _A_ which can be arbitrarily complex.
Even for the simple case of _A=⊤_ we are now left with refuting _⊤ ⇒
⊥_ which is no more simple then _⊥_.

Gerhard Gentzen solved this problem in the 1930s by normalization<a name="Gentzen35-up">[<a href="#Gentzen35">1</a>]</a>.
In the case of IPL, this states that every provable proposition also
has a proof in normal form.  And normal forms are much more suited to
analysis; it is easy to argue that there is no normal proof of _⊥_.

But consistency can also be shown model-theoretically.  In the case of
classical propositional logic, one model is the Tarski semantics which
assigns to each proposition its truth value (basically, truth-table
semantics).  For IPL, this model is sound but not adequate as it validates
e.g. the law of excluded middle which is not provable in IPL.

Instead, IPL is interpreted in _Kripke models_.  A Kripke model is
parametrized by a preorder _W_ of _worlds_ where _w' ≤ w_ can be
thought of as "_w'_ is a future of _w_" and formulas _A_ are
interpreted as truth values _⟦A⟧w_ relative to a world _w_.  The
interpretation is monotone in the sense that _⟦A⟧w_ implies _⟦A⟧w'_
when _w' ≤ w_, so "knowledge does not disappear", or "statements can
only become more true in the future".  Implication _A ⇒ B_ is interpreted as _⟦A⇒B⟧w
= ∀w'≤w. ⟦A⟧w' ⇒ ⟦B⟧w'_, giving implication its intuitionistic flavor
and refuting excluded middle.  Absurdity _⊥_ is interpreted as "false"
in any world.  The fundamental theorem states that any provable
formula is true in all worlds of all Kripke models; thus consistency
follows since _⟦⊥⟧w_ is never true.

Models give us a concept of _truth_ of a proposition, and allow us to
study the _completeness_ of our logical system: Is every _true_
formula also _provable_?  IPL is actually complete for Kripke models<sup><a name="Footnote1-up"><a href="#Footnote1">1</a></a></sup>.
So if a proposition _A_ is valid in all Kripke models, then also in
the model where the set _W_ of worlds are lists _Γ_ of hypotheses
(i.e., contexts), and _Γ' ≤ Γ_ holds if _Γ_ is a sublist of _Γ'_.  By
induction on the proposition _A_, we can extract an even _normal_
proof of _A_ from _⟦A⟧_.

By formulating the soundness and completeness proofs for Kripke models
in a constructive meta theory, such as Agda, we can obtain a
normalization procedure by composition of the soundness and
completeness arguments: From a proof of _A_ we get an element of _⟦A⟧_
from which we extract a normal proof of _A_.  This procedure is called
NbE.  By the Curry–Howard correspondence between IPL and STLC, we obtain a normalizer for STLC.

In the lecture I want to spell out the argument for the negative
fragment of IPL first (_⊤_, _∧_, _⇒_), and time-permitting also for
the positive connectives (_⊥_, _∨_).

<!-- ## Footnotes -->

1. <a name="Footnote1"><a href="#Footnote1-up">^</a></a> The completeness proof of IPL for Kripke models is constructive for the negative fragment, but requires classical arguments for the positive connectives.  The concept of Kripke model can be refined to _Beth model_ by adding a _cover_ relation between world sets.  The completeness proof of IPL for Beth models can be carried out constructively. Consequently, when implementing NbE for full IPL, we need to use a Beth model or an equivalent formulation of coverage in our semantics.

## Lecture material

* <a name="Handout">[PDF Handout](https://andreasabel.github.io/ipl/nbeSum.pdf)</a>
* <a name="Code">[Agda HTML listing](https://andreasabel.github.io/ipl/html/NfModelCaseTree.html)</a> (for full IPL, including the positive connectives)
* <a name="Notes">[Markdown Notes](https://github.com/InitialTypes/Club/blob/master/lectures/ipl/nbe-ipl.md)</a>

## Exercises

* Solve one of the 19 exercises on <a href="#Handout">the handout</a>
* Solve the exercise and question in <a href="#Notes">the notes</a> in [section "Application of Kripke models: IPL is non-classical"](https://github.com/InitialTypes/Club/blob/master/lectures/ipl/nbe-ipl.md#application-of-kripke-models-ipl-is-non-classical)
* Give a Kripke model that refutes the law of excluded middle, double-negation elimination, and Peirce's law _((A ⇒ B) ⇒ A) ⇒ A)_
* Give a Kripke model that refutes the Gödel–Dummett law _(A ⇒ B) ∨ (B ⇒ A)_
* Show that IPL has the finite-model property and conclude that IPL is decidable
* Show that IPL has the disjunction property and conclude (again) that the law of excluded middle is not a theorem of IPL
  <!-- * Show that the monad [_Cover_](https://andreasabel.github.io/ipl/html/NfModelCaseTree.html#290) is not idempotent -->
  <!-- * Show that the monad [_Cover_](https://andreasabel.github.io/ipl/html/NfModelCaseTree.html#290) is strong but not product-preserving -->
* Show that evaluation in the universal model followed by the completeness proof produces _βη_-equal proof terms, that is _[_norm_](https://andreasabel.github.io/ipl/html/NfModelCaseTree.html#5843) t =<sub>βη</sub> t_

## References

1. <a name="Gentzen35"><a href="#Gentzen35-up">^</a></a> Gerhard Gentzen, _Untersuchungen über das logische Schließen_,
   Mathematische Zeitschrift, 1935.
   English translation PDF: https://www.cs.cmu.edu/~crary/819-f09/Gentzen35.pdf

## Other resources

Related ITC talks:
- Andreas, [From Normalization by Evaluation to Call-By-Push-Value](Abstracts.2020.NbE.CBPV)
- Nachi, [Normalization for typed lambda calculus with co-products](Abstracts.2018.NbE.STLC)
- Frederik, [Kripke-style semantics for simply typed lambda calculus](Abstracts.2018.STLC.Kripke)

Related implementations:
- Andras Kovacs, [A Machine-Checked Correctness Proof of Normalization by Evaluation for Simply Typed Lambda Calculus](https://github.com/AndrasKovacs/stlc-nbe)
- Andreas Abel, [Normalization by Evaluation for IPL, Call-By-Push-Value, and Polarized Lambda Calculus (without soundness)](https://github.com/andreasabel/ipl)

## Bibliography

<!-- - Evert Willem Beth. Semantic Construction of Intuitionistic
  Logic. 1956. -->
<!-- - Saul Aaron Kripke. Semantical Analysis of Intuitionistic Logic.
  1965. -->
- Wim Veldman. [An Intuitionistic Completeness Theorem for
  Intuitionistic Predicate
  Logic.](https://doi.org/10.1017/S0022481200051859)
  J. Symb. Log. 41(1), pp. 159-166, 1976. _Notes:_ Intuitionistic
  logic with positive formulas `⊥` and `A ∨ B`, Kripke models with
  "exploding nodes".
  <!-- - Anne Sjerp Troelstra, Dirk van Dalen. Constructivism in Mathematics,
  An Introduction, Volume 1 and 2. Studies in Logic and the
  Foundations of Mathematics 121 and 123, North-Holland Publishing
  Co., Amsterdam, 1988. -->
- Thorsten Altenkirch, Martin Hofmann, Thomas Streicher. [Categorical
  Reconstruction of a Reduction Free Normalization
  Proof.](https://doi.org/10.1007/3-540-60164-3_27) Category Theory
  and Computer Science 1995, pp. 182-199, 1995.
- Thorsten Altenkirch, Peter Dybjer, Martin Hofmann, Philip J. Scott.
  [Normalization by Evaluation for Typed Lambda Calculus with
  Coproducts.](https://doi.org/10.1109/LICS.2001.932506) LICS 2001,
  pp. 303-310, 2001.
- Guram Bezhanishvili, Wesley H. Holliday. [A Semantic Hierarchy for
  Intuitionistic Logic.](https://doi.org/10.1016/j.indag.2019.01.001)
  Indagationes Mathematicae 30(3), pp. 403-469, 2019.
