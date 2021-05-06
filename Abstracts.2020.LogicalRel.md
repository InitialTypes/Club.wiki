# Logical Relations

*by Andreas Abel*

## Abstract

We start Model May with a lecture on logical relations. I will present
logical relations for

- simply-typed combinatory logic (variable-free &lambda;-calculus)
- simply-typed &lambda;-calculus (STLC)

## Material

- [Skriptum](https://github.com/InitialTypes/Club/blob/master/lectures/logical-relation/lr.md)
- [Logical relation for combinatory logic](https://github.com/InitialTypes/Club/blob/master/lectures/logical-relation/src/GoedelsT-SKK.agda) in Agda
- [Logical relation for STLC](https://github.com/InitialTypes/Club/blob/master/lectures/logical-relation/src/CBN-GoedelsT.agda) in Agda

## Notes

Let <math><mi>𝒞</mi></math> be a locally small category with a terminal object <math><mi>𝟏</mi></math>.

The _[global sections functor](https://ncatlab.org/nlab/show/global+section)_ <math><mi mathvariant="normal">Γ</mi></math> is defined as the functor
<math>
  <mi>Hom</mi>
  <mo stretchy="false">(</mo>
  <mi>𝟏</mi>
  <mo>,</mo>
  <mi>–</mi>
  <mo stretchy="false">)</mo>
  <mo>:</mo>
  <mi>𝒞</mi>
  <mo>→</mo>
  <mi>Set</mi>
</math>
that sends objects <math><mi>X</mi></math> to the set
<math>
  <mi>Hom</mi>
  <mo stretchy="false">(</mo>
  <mi mathvariant="normal">𝟏</mi>
  <mo>,</mo>
  <mi>X</mi>
  <mo stretchy="false">)</mo>
</math>
.

<math><mi mathvariant="normal">Γ</mi></math> preserves (small) limits.[[nLab](https://ncatlab.org/nlab/show/hom-functor+preserves+limits)]

The _[scone or Freyd cover](https://ncatlab.org/nlab/show/Freyd+cover)_
<math>
  <mover>
    <mi>𝒞</mi>
    <mo>¯</mo>
  </mover>
</math>
is defined as the category
<math>
  <mi>Set</mi>
  <mo>↓</mo>
  <mi mathvariant="normal">Γ</mi>
</math>
whose objects are given by a set <math><mi>M</mi></math>, an object <math><mi>X</mi></math> and a function
<math>
  <mi>f</mi>
  <mo>:</mo>
  <mi>M</mi>
  <mi>→</mi>
  <mi mathvariant="normal">Γ</mi>
  <mo stretchy="false">(</mo>
  <mi>X</mi>
  <mo stretchy="false">)</mo>
</math>
.

If <math><mi>𝒞</mi></math> is cartesian closed, then so are
<math>
  <mover>
    <mi>𝒞</mi>
    <mo>¯</mo>
  </mover>
</math>
and
<math>
  <mover>
    <mi>𝒞</mi>
    <mo>¯</mo>
  </mover>
  <mo>→</mo>
  <mi>𝒞</mi>
</math>
. This holds more generally for
<math>
  <mi>𝒟</mi>
  <mo>↓</mo>
  <mi>F</mi>
  <mo>→</mo>
  <mi>𝒟</mi>
</math>
when the category <math><mi>𝒟</mi></math> is finitely complete and cartesian closed, and the functor
<math>
  <mi>F</mi>
  <mo>:</mo>
  <mi>𝒞</mi>
  <mo>→</mo>
  <mi>𝒟</mi>
</math>
preserves finite products.

## References

1. G.D. Plotkin. [Lambda-definability and logical
   relations](https://homepages.inf.ed.ac.uk/gdp/publications/logical_relations_1973.pdf). Memorandum,
   School of Artificial Intelligence, University of Edinburgh, 1973.
2. G.D. Plotkin. [Lambda-definability in the full type
   hierarchy](https://homepages.inf.ed.ac.uk/gdp/publications/Lambda_Definability.pdf). In
   _To H.B. Curry: Essays on Combinatory Logic, Lambda Calculus and
   Formalism_, pages 363–373. Academic Press, 1980.
3. H. Friedman. [Equality between
   Functionals](https://doi.org/10.1007/BFb0064870). In R. Parikh,
   editor, _Logic Colloquium — Symposium on Logic held at Boston
   1972–73_, Lecture Notes in Mathematics, volume 453, pages
   22–37. Berlin, Heidelberg, 1975.

## Bibliography

1. J.C. Mitchell and A. Scedrov. [Notes on sconing and relators](https://doi.org/10.1007/3-540-56992-8_21). In _CSL’92_, pages 352–378. Springer Verlag LNCS 702, 1993.
2. M. Shulman. [Scones, Logical Relations, and Parametricity](https://golem.ph.utexas.edu/category/2013/04/scones_logical_relations_and_p.html). On _The n-Category Café_, 2013.

1. R.O. Gandy. [On Axiomatic Systems in Mathematics and Theories in
   Physics](https://doi.org/10.17863/CAM.16125). University of
   Cambridge, UK, 1953.
2. W.A. Howard. [Hereditarily Majorizable Functionals of Finite
   Type](https://link.springer.com/content/pdf/bbm%3A978-3-540-37806-8%2F1.pdf). In
   A.S. Troelstra, editor, _Metamathematical Investigation of
   Intuitionistic Arithmetic and Analysis_, pages 454–485. Berlin,
   Heidelberg, 1973.
3. Robert Milne. [The Formal Semantics of Computer Languages and their
   Implementations](http://ethos.bl.uk/OrderDetails.do?uin=uk.bl.ethos.465753). University
   of Cambridge, UK, 1974.
4. J.C. Reynolds. [Types, Abstraction and Parametric
   Polymorphism](https://commie.club/papers/reynolds83:parametricity.pdf). International
   Federation for Information Processing Congress 1983, pages
   513–523, 1983.

1. C. Hermida, U.S. Reddy, and E.P. Robinson. [Logical Relations and
   Parametricity — A Reynolds Programme for Category Theory and
   Programming
   Languages](https://doi.org/10.1016/j.entcs.2014.02.008). Electronic
   Notes in Theoretical Computer Science, Volume 303, pages
   149–180, 2014.

1. P.J. Freyd and A. Scedrov. _Categories, Allegories_. Mathematical Library, North-Holland, 1990.
2. J. Lambek and P.J. Scott. _Introduction to Higher-Order Categorical Logic_. Cambridge studies in advanced mathematics 7, Cambridge University Press, 1986.
3. A. Scedrov and P.J. Scott. A note on the Friedman slash and Freyd covers. In A.S. Troelstra and D. van Dalen, editors, _The L. E. J. Brouwer Symposium_, pages 443–452. North-Holland, 1982.

1. Y. Lafont. _Logiques, Categories & Machines_. Thèse de Doctorat, Université Paris VII, 1988.

1. R. Statman. [Logical relations and the typed lambda calculus](https://doi.org/10.1016/S0019-9958(85)80001-2). _Information and Control_, 65:85–97, 1985.
2. J.C. Mitchell. [Type systems for programming languages](https://doi.org/10.1016/b978-0-444-88074-1.50013-5). In J. van Leeuwen, editor, _Handbook of Theoretical Computer Science_, pages 365–458. North-Holland, 1990.

## Related Talks

- Andreas and Sandro, [Simply-Typed λ-Calculus and Cartesian Closed Categories](Abstracts.2020.STLCCC)
