# Normalization-by-Evaluation by Example

*by Carlos Tomé Cortiñas*

## Abstract

In this talk I will present the technique of Normalization by Evaluation 
through the somewhat simple example of normalization for the theory of free 
monoids. Below you can find a detailed outline of the talk.

1. Examples of normal forms:
   1. Multiplication on natural numbers with variables:
      `x2^2 * (x3^1 * (x58^4 * (x102^1 * 57)))`
   2. Disjunctive normal forms of <em>classical</em> propositional
      logic:
      `(A ∧ B) ∨ ((¬A ∧ B) ∨ (¬A ∧ ¬B))` (full) or `¬A ∨ B` (prime)
      <!-- clauses ordered lexicographically starting from the
      ordering `A ⩽ ¬A ⩽ B ⩽ ¬B` of literals -->
   3. Natural deduction for noncommutative multiplicative conjunction
      `⊗` of linear propositional logic
      <!-- normal forms not only unique for a given proof but a given
      sequent, see MacLane's coherence theorem for monoidal categories
      -->
   4. Simply-typed lambda calculus/Natural deduction for
      intuitionistic propositional logic

2. The unityped theory of free monoids, i.e. the unityped theory of
   monoids with constants (but no additional equations)

3. Normal forms: either unit or a right-associated nonempty list of
   constants; alternatively: left-associative, or nonempty lists of
   constants ending with unit
   <!-- flattened binary trees (with empty or labelled leaves) -->

4. Normalization by evaluation (Haskell)
   1. Observation: normal forms support/are closed under the monoid
      operations
   2. Interpretation of the syntax/language of monoids in an arbitrary
      monoid
   3. Putting things together: a normalization function for formal
      monoid expressions

## Material

- Haskell [code](https://github.com/InitialTypes/Club/blob/wip-abstracts-2021-nbe/lectures/demystifying-nbe/FreeMonoids.hs)

## Exercises

NbE for:

1. Free monoids using difference lists
2. Free commutative monoids
3. Free monoids with variables
4. Simple arithmetic expressions with variables

## Related Talks

- Nachiappan Valliappan, [Reduction-based Normalization](Abstracts.2021.Reduction)

## Bibliography

1. Joachim Lambek. [Deductive Systems and Categories I. Syntactic
   Calculus and Residuated
   Categories.](https://doi.org/10.1007/BF01703261) Math. Syst. Theory
   2(4), pp. 287-318, 1968.
2. Michael Hedberg. [Normalising the Associative Law: An Experiment
   with Martin-Löf's Type Theory.](https://doi.org/10.1007/BF01245632)
   Formal Aspects Comput. 3(3), pp. 218-252, 1991.
3. Ilya Beylin, Peter Dybjer. [Extracting a Proof of Coherence for
   Monoidal Categories from a Proof of Normalization for
   Monoids.](https://doi.org/10.1007/3-540-61780-9_61) TYPES 1995,
   pp. 47-61, 1995.
4. Thorsten Altenkirch, Martin Hofmann, Thomas Streicher.
   [Categorical Reconstruction of a Reduction Free Normalization
   Proof.](https://doi.org/10.1007/3-540-60164-3_27) Category Theory
   and Computer Science 1995, pp. 182-199, 1995.
5. Peter Dybjer. [Normalization by
   Evaluation.](https://www.cse.chalmers.se/~peterd/slides/Leicester.pdf)
   Notes: Slides for a
   [course](https://www.cs.le.ac.uk/events/mgs2009/courses/courses.html#anchorPeter)
   at [Midlands Graduate School in the Foundations of Computing
   Science (MGS)](https://www.cs.nott.ac.uk/MGS/)
   [2009](https://www.cs.le.ac.uk/events/mgs2009/), Leicester, UK.
