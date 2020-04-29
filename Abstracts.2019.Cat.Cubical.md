# Univalent Categories — A formalization of category theory in Cubical Agda

*by Frederik Hanghøj Iversen*

## Abstract

The usual notion of propositional equality in intensional type-theory
is restrictive. For instance it does not admit functional
extensionality nor univalence.[2] This poses a severe limitation on
both what is provable and the re-usability of proofs. Recent
developments have, however, resulted in cubical type theory[3], which
permits a constructive proof of univalence. The programming language
Agda has been extended with capabilities for working in such a
cubical setting.[4] This thesis[1] will explore the usefulness of
this extension in the context of category theory. The thesis will
motivate the need for univalence and explain why propositional
equality in cubical Agda is more expressive than in standard Agda.
Alternative approaches to Cubical Agda will be presented and their
pros and cons will be explained. As an example of the application of
univalence, two formulations of monads will be presented: Namely
monads in the [monoidal form](https://ncatlab.org/nlab/show/monad#monads) and
monads in the [Kleisli form](https://ncatlab.org/nlab/show/extension+system#definition).
Using univalence, it will be shown how these are equal. Finally the
thesis will explain the challenges that a developer will face when
working with cubical Agda and give some techniques to overcome these
difficulties. It will suggest how further work can help alleviate
some of these challenges.

## References

1. Frederik Hanghøj Iversen. 2018. Univalent Categories — A
   Formalization of Category Theory in Cubical Agda.
   [Master Thesis](https://odr.chalmers.se/bitstream/20.500.12380/256404/1/256404.pdf),
   [Repository](https://github.com/fredefox/cat).
2. The Univalent Foundations Program. 2013. Homotopy Type Theory:
   Univalent Foundations of Mathematics.
   [Book](http://saunders.phil.cmu.edu/book/hott-online.pdf).
3. Cyril Cohen, Thierry Coquand, Simon Huber, Anders Mörtberg. 2016.
   Cubical Type Theory: A Constructive Interpretation of the
   Univalence Axiom.
   [Paper](https://arxiv.org/pdf/1611.02108).
4. Andrea  Vezzosi, Anders Mörtberg, Andreas Abel. 2019. Cubical
   Agda: A Dependently Typed Programming Language with Univalence and
   Higher Inductive Types.
   [Paper](https://dl.acm.org/doi/pdf/10.1145/3341691),
   [Documentation](https://agda.readthedocs.io/en/latest/language/cubical.html),
   [Library](https://github.com/agda/cubical/).
5. Anders Mörtberg. 2019. Cubical Methods in Homotopy Type Theory and
   Univalent Foundations.
   [Lecture Notes](https://staff.math.su.se/anders.mortberg/papers/cubicalmethods.pdf).
6. Agda Github Community. 2019. A New Categories Library for Agda.
   [Repository](https://github.com/agda/agda-categories). This is a rewrite of [Daniel Peebles](https://github.com/copumpkin)' [library](https://github.com/copumpkin/categories), which is based on [Stevan Andjelkovic](https://github.com/stevana)'s [library](http://web.student.chalmers.se/~stevan/ctfp/html/README.html) (dead link).
7. Steve Awodey. 2006, 2010. Category Theory.
   [Book](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.211.4754&rep=rep1&type=pdf).
