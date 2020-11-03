# Simply-typed lambda-calculus and cartesian closed categories

*by Andreas Abel*

Lecture scheduled for Thu, 30 Nov 2017.

## Part 1: Lambda-calculus

- Recapitulation of simply-typed lambda-calculus (STLC)
- Explicit substitutions
- Equational theory for STLC with explicit substitutions
- Nameless presentation (de Bruijn style)
- Agda-implementation of STLC

## Part 2: Categories

- Categories: basic definition
- Cartesian closed categories (CCCs)
  * Unit type (terminal object)
  * Product type (product object)
  * Function type (exponential object)
- The internal language of CCCs
- Agda-implementation of this internal language

## Part 3: The connection

- Interpreting STLC in CCCs
- STLC with products
- Implementing the internal language of CCCs in STLC with products

## Exercises

[Exercises](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/notes/stlccc.pdf)

## Literature

Reading on this lecture:
- Wikipedia, [Curry-Howard-Lambek-Correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence#Curry.E2.80.93Howard.E2.80.93Lambek_correspondence)
- Andreas Abel, [Lambda-Kalkül](http://www.cse.chalmers.se/~abela/lambda.pdf), Kapitel 7 (7.0, 7.3, 7.4) und 9 (9.0, 9.1, 9.3, 9.4) (in German)
- Jonathan Prieto-Cubides, [The Simply Typed Lambda Calculus](https://github.com/jonaprieto/stlctalk), [slides](https://github.com/jonaprieto/stlctalk/blob/master/slides/slides.pdf): From named terms to de Bruijn terms; type-checking. Based on [Agda code by gergoerdi](https://github.com/gergoerdi/stlc-agda)
- Steve Awodey, [Category theory](https://www.andrew.cmu.edu/course/80-413-713/notes/), [Section 6.6](https://www.andrew.cmu.edu/course/80-413-713/notes/chap06.pdf#page=18)
- Joachim Lambek and Philip J. Scott, [Introduction to higher order categorical logic](https://archive.org/details/introductiontohi0000lamb/mode/2up)

Further reading on categorical logic of typed lambda-calculus:
- Simon Castellan and Pierre Clairambault and Peter Dybjer, [Categories with Families: Unityped, Simply Typed, and Dependently Typed](https://arxiv.org/abs/1904.00827), see [Section 4](https://arxiv.org/pdf/1904.00827.pdf#page=17) for the simply-typed case

Further reading on lambda-calculus:
- Peter Selinger, [Lecture Notes on the Lambda Calculus](http://www.mathstat.dal.ca/~selinger/papers/lambdanotes.pdf)
- Ralph Loader, [Notes on Simply Typed Lambda Calculus](http://www.lfcs.inf.ed.ac.uk/reports/98/ECS-LFCS-98-381/ECS-LFCS-98-381.pdf)
