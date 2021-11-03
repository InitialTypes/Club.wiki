# Kripke-style semantics for simply typed lambda calculus

*by Frederik Folkmar Ramcke*

# Abstract

This week I will present two ways of giving semantics to the simply
typed lambda calculus (STLC): Henkin semantics and Kripke
semantics. While the former correspond more naturally to how we
intuitively assign meaning to STLC terms, they are not complete (for
some notion of completeness). Hence the main focus of the talk, which
will be a presentation of Kripke-style semantics (based on <a
name="MM91-up">[<a href="#MM91">1</a>]</a>) for which we will derive a
well-known completeness theorem.

If time permits I would also like to discuss one or multiple of the
following related points:

- the different notions of completeness and their relation to the
  presentation of STLC as a computational calculus vs. an
  intuitionistic propositional logic
- how 'normalisation by evaluation' arises from the completeness proof
- how we can frame both Henkin and Kripke semantics as special cases
  of categorical semantics in cartesian closed categories

<!--

# Notes

The crucial difference between Henkin and Kripke semantics seems to be
that, while both are essentially applicative/Cartesian closed
structures, in Henkin models nonemptiness of (the interpretation of) a
type implies the existence of an inhabitant of that type.

-->

# References

1. <a name="MM91">[<a href="#MM91-up">^</a>]</a> John C. Mitchell,
   Eugenio Moggi. [Kripke-Style Models for Typed lambda
   Calculus.](https://doi.org/10.1016/0168-0072(91)90067-V) Ann. Pure
   Appl. Log. 51(1-2), pp. 99-124, 1991.

# Bibliography

1. Leon Henkin. [Completeness in the Theory of
   Types.](https://doi.org/10.2307/2266967) Journal of Symbolic Logic
   15(2), pp. 81-91, 1950.
2. Harvey Friedman. [Equality between
   functionals.](https://doi.org/10.1007/BFb0064870) Logic Colloquium
   1972, pp. 22-37. Lecture Notes in Mathematics 453, Springer 1975.
3. Albert R. Meyer. [What is a Model of the Lambda
   Calculus?](https://doi.org/10.1016/S0019-9958(82)80087-9)
   Information and Control 52(1), pp. 87-122, 1982. Note: For the
   claim that _environment_/_natural semantic_ models and
   _combinatory_ models are equivalent notions see the "Combinatory
   Model Theorem".
4. Richard Statman. [Equality between functionals
   revisited.](https://doi.org/10.1016/S0049-237X(09)70166-1) Harvey
   Friedman's research on the foundations of mathematics, pp. 331-338.
   Studies in logic and the foundations of mathematics 117,
   North-Holland 1985.
