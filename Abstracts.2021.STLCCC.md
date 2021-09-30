# Simply-Typed λ-Calculus and Cartesian Closed Categories

*by Sandro Stucki and Andreas Abel*

Three-part lecture series scheduled for Sep 16 and 23 and 30, 2021.

## <a name="part-i">Part I: Simply-Typed λ-Calculus</a>

[Lecture](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/slides/lecture1/slides.pdf)
given by Sandro Stucki.

- Recapitulation of simply-typed λ-calculus (STLC) with named bound
  variables, judgements `Γ ⊢`, `⊢ A`, `Γ ⊢ t : A`, `Γ ⊢ t = u : A`,
  and function types `A → B`
- Internalization of substitutions as terms by adding judgements `Δ ⊢
  σ : Γ`, `Δ ⊢ σ = τ : Γ` and explicit substitutions `Δ ⊢ t ∘ σ : A`
- Nameless representation of bound variables ([de
  Bruijn](https://en.wikipedia.org/wiki/De_Bruijn_index) style)
- Reduction of de Bruijn indices `n` to weakenings `0 ∘ pⁿ` of the
  first de Bruijn index `0` by adding substitutions `Γ, A ⊢ p : Γ`
- Internalization of contexts as types by adding unit and product
  types `1` and `A × B`

## <a name="part-ii">Part II: Cartesian Closed Categories</a>

[Lecture](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/notes/ccc.pdf)
given by Andreas Abel.

- Categories: Basic definition and structures of the algebra of
  functions
- Cartesian closed categories (CCCs) `𝒞` with a choice of
  * Terminal object `1 : 1 → 𝒞`
  * Binary products `-×- : 𝒞 × 𝒞 → 𝒞`
  * Exponential/internal hom objects <code>-<sup>A</sup> : 𝒞 →
    𝒞</code> for each `A : 𝒞`

<!--
Note that each of these three categorical structures can be defined as
"the" right adjoint to a previously defined functor, and thus both by
a universal property but also purely equationally.
-->

## <a name="part-iii">Part III: Exercises about the correspondence</a>

In this part we plan to work out in groups (some) of the following topics:

- Prove the equivalence of the two definitions of Cartesian Closed
  Categories,
  [CCC<sub>1</sub>](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/src/CCC.agda)
  with <code>eval : B<sup>A</sup> × A → B</code> and
  [CCC<sub>2</sub>](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/src/CCC2.agda)
  with <code>apply(t : C → B<sup>A</sup>,u : C → A) : C → B</code> (in
  Agda)
- Prove the equivalence of the two definitions of a CCC with a strong
  monad,
  [ML<sub>1</sub>](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/src/ML1.agda)
  with <code>bind : M(A) × M(B)<sup>A</sup> → M(B)</code> and
  [ML<sub>2</sub>](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/src/ML.agda)
  with <code>mu : M(M(A)) → M(A)</code>, <code>M(t : A → B) : M(A) →
  M(B)</code>, <code>tau : A × M(B) → M(A × B)</code> (in Agda)
- Prove that the collection of substitutions for any name-free
  substitution calculus (with or without explicit weakening) form a
  category, this category has finite products, and this category is
  equivalent to the category of types if the calculus has finite
  products (in Agda)
- Do exercises from Andreas'
  [ccc.pdf](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/notes/ccc.pdf)
  (with pen on paper)
- Read [section
  6.6](https://www.andrew.cmu.edu/course/80-413-713/notes/chap06.pdf#page=18)
  in Awodey's book (see literature below) and do [exercise
  14](https://www.andrew.cmu.edu/course/80-413-713/notes/chap06.pdf#page=28)
  (set-theoretic models of the theory of a reflexive domain) (with pen
  on paper or [in
  Agda](https://github.com/InitialTypes/Club/blob/master/lectures/stlc-ccc/src/Exercises/Awodey/Chap06/Ex14.agda)).

## Slides, Notes, Exercises and Code

- Slides:
  - [Part
    I](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/slides/lecture1/slides.pdf)

- Lecture notes and exercises:
  <!--
  - [Part
    I](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/notes/stlccc.pdf)
  -->
  - [Part
    II](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/stlc-ccc/notes/ccc.pdf)

- Code:
  - An [Agda
    mechanization](https://github.com/InitialTypes/Club/tree/master/lectures/stlc-ccc/src)
    of the lectures
  - The [agda-categories
    library](https://github.com/agda/agda-categories) contains Agda
    versions of most of the definitions, examples and exercises
    covered in the second lecture

## Literature

Reading on this lecture:

- Wikipedia,
  [Curry–Howard–Lambek-Correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence#Curry.E2.80.93Howard.E2.80.93Lambek_correspondence)
- Martín Abadi, Luca Cardelli, Pierre-Louis Curien and Jean-Jacques
  Lévy, [Explicit
  Substitutions](https://pauillac.inria.fr/~levy/pubs/90popljfp.pdf)
  (aka the λσ-calculus)
- Andreas Abel,
  [Lambda-Kalkül](http://www.cse.chalmers.se/~abela/lambda.pdf),
  Kapitel 7 (7.0, 7.3, 7.4) und 9 (9.0, 9.1, 9.3, 9.4) (in German)
- Jonathan Prieto-Cubides, [The Simply Typed Lambda
  Calculus](https://github.com/jonaprieto/stlctalk),
  [slides](https://github.com/jonaprieto/stlctalk/blob/master/slides/slides.pdf):
  From named terms to de Bruijn terms; type-checking. Based on [Agda
  code by gergoerdi](https://github.com/gergoerdi/stlc-agda)
- Steve Awodey, [Category
  theory](https://www.andrew.cmu.edu/course/80-413-713/notes/),
  [Section
  6.6](https://www.andrew.cmu.edu/course/80-413-713/notes/chap06.pdf#page=18)
- Joachim Lambek and Philip J. Scott, [Introduction to higher order
  categorical
  logic](https://archive.org/details/introductiontohi0000lamb/mode/2up)

Further reading on categorical logic of typed λ-calculus:

- Simon Castellan and Pierre Clairambault and Peter Dybjer,
  [Categories with Families: Unityped, Simply Typed, and Dependently
  Typed](https://arxiv.org/abs/1904.00827), see [Section
  4](https://arxiv.org/pdf/1904.00827.pdf#page=17) for the
  simply-typed case
- <i>n</i>Lab,
  [Closed](https://ncatlab.org/nlab/show/closed+category#examples)
  [Cartesian](https://ncatlab.org/nlab/show/cartesian+multicategory)
  [multicategories](https://ncatlab.org/nlab/show/multicategory)

Further reading on λ-calculus:

- Peter Selinger, [Lecture Notes on the Lambda
  Calculus](http://www.mathstat.dal.ca/~selinger/papers/lambdanotes.pdf)
- Ralph Loader, [Notes on Simply Typed Lambda
  Calculus](http://www.lfcs.inf.ed.ac.uk/reports/98/ECS-LFCS-98-381/ECS-LFCS-98-381.pdf)
- Paul Blain Levy, [Typed λ-calculus: course
  notes](https://www.cs.bham.ac.uk/~pbl/mgsall.pdf)

Related talks:

- Andreas, [Simply-typed lambda-calculus and cartesian closed
  categories](Abstracts.2017.STLCCC)
- Nachi, [Categorical Combinators](Abstracts.2019.Cat.Combinators)
- Andreas and Sandro, [Simply-Typed λ-Calculus and Cartesian
  Closed Categories](Abstracts.2020.STLCCC)
