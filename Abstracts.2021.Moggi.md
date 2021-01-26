# Notions of Computations and Monads
*by Carlos Tomé*

Monads are pervasive nowadays in programming languages. Pure functional
languages, such as Haskell, go even further and use monads like IO as the
centerpiece to structure programs that producte side-effects (e.g. printing to
the screen).  The concept of monad was developed in the framework of Category
Theory during the 50s and 60s but it wasn't until much later, in the 90's, that
found its way into Computer Science thanks to Eugenio Moggi. Indeed his very
celebrated insight was that monads serve as a unifying concept to give
semantics to effectful computations. In this talk, I will try to explain and
motivate Moggi's idea. To that matter, and following his lead, I will look at
two simple languages, the computational lambda-calculus and the metalanguage.

References to Moggi's papers:

  - 1991: [Notions of Computations and Monads](https://www.sciencedirect.com/science/article/pii/0890540191900524) (main reference)
  - 1989: [Computational Lambda-Calculus and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/lics89.pdf) (paper, does not include the sections 2.2 Embedding of a computational model in a topos, 5 Untyped &lambda;<sub>c</sub>-models, and 6 Reduction)
- 1988: [Computational Lambda-Calculus and Monads](https://person.dibris.unige.it/moggi-eugenio/ftp/lc88.pdf) (technical report)
  
References to work by others:

  - 1994: [Representing Monads](https://dl.acm.org/citation.cfm?id=178047) Andrzej Filinski
  - 1990: [Direct models for the computational lambda calculus](https://www.lfcs.inf.ed.ac.uk%2Freports%2F98%2FECS-LFCS-98-400%2FECS-LFCS-98-400.ps) Carsten Führmann