# Notions of Computation and Monads

*by Carlos Tomé Cortiñas*

## Abstract

Monads are pervasive nowadays in programming languages. Pure functional
languages, such as Haskell, go even further and use monads like IO as the
centerpiece to structure programs that produce side-effects (e.g. printing to
the screen). The concept of monad was developed in the framework of Category
Theory during the 50s and 60s but it wasn't until much later, in the 90's, that
found its way into Computer Science thanks to Eugenio Moggi. Indeed his very
celebrated insight was that monads serve as a unifying concept to give
semantics to effectful computations. In this talk, I will try to explain and
motivate Moggi's idea. To that matter, and following his lead, I will look at
(a fragment of) the computational lambda-calculus &lambda;<sub>c</sub> [Führmann, [Appendix A](https://www.lfcs.inf.ed.ac.uk/reports/98/ECS-LFCS-98-400/ECS-LFCS-98-400.pdf#page=24)], an impure programming
language, and discuss how monads can be used to construct models.

References to Moggi's papers:

  - 1991: [Notions of Computation and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/ic91.pdf) (main reference)
  - 1989: [Computational Lambda-Calculus and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/lics89.pdf) (paper, does not include the sections 2.2 Embedding of a computational model in a topos, 5 Untyped &lambda;<sub>c</sub>-models, and 6 Reduction)
  - 1988: [Computational Lambda-Calculus and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/lc88.pdf) (technical report)

References to work by others:

  - 1994: [Representing Monads](https://dl.acm.org/citation.cfm?id=178047) Andrzej Filinski
  - 1990: [Direct Models for the Computational Lambda-Calculus](https://www.lfcs.inf.ed.ac.uk/reports/98/ECS-LFCS-98-400/ECS-LFCS-98-400.pdf) Carsten Führmann

Computational effects and algebra:

  - 2018: [What is algebraic about algebraic effects and handlers?](https://arxiv.org/pdf/1807.05923) Andrej Bauer

Monads and Kleisli triples:

  - 1976: [Algebraic Theories](https://doi.org/10.1007/978-1-4612-9860-1) Ernest Manes
  - 1978: [Categories for the Working Mathematician](https://doi.org/10.1007/978-1-4757-4721-8) Saunders Mac Lane

Related talks:

  - 2019: [Moggi's Computational Lambda-Calculus and Monads](Abstracts.2019.Monads) Sandro Stucki

## Examples

- the Kleisli category of the maybe monad
  <math><mrow><mi>X</mi><mo>&mapsto;</mo><mrow><mi>X</mi><mo>+</mo><mn>1</mn></mrow></mrow></math>
  is (isomorphic to) the category of sets and partial functions
- the Kleisli category of the powerset monad
  <math><mrow><mi>X</mi><mo>&mapsto;</mo><mrow><mi>&weierp;</mi><mrow><mo>(</mo><mi>X</mi><mo>)</mo></mrow></mrow></mrow></math>
  is (isomorphic to) the category of sets and relations

<!--

Footnotes:

  1. <a name="footnote-1">[^](#footnote-1-up)</a> a monad is usually
     given by a module/record/type class instance containing a type
     constructor `M` and two functions of the polymorphic types
     `forall a. a -> M a` and `forall a b. M a -> (a -> M b) -> M b`
     that should satisfy some specification; from these one can derive
     functions of the (also polymorphic) types `forall a b. (a -> b)
     -> M a -> M b`, `forall a. a -> M a`, `forall a. M (M a) -> M a`,
     and `forall a b. a -> M b -> M (a x b)` that satisfy a
     corresponding specification (and vice versa)

-->