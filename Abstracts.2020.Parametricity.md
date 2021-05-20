# Parametricity

*by Andreas Abel*

## Abstract

We have a look at parametricity, continuing [last
week](Abstracts.2020.LogicalRel)'s topic of logical relation.

- parametric polymorphism (System F)
- relational semantics via logical relations
- "theorems for free"

The relational semantics allows us to prove properties of polymorphic
functions, e.g. that any total function of type `forall a. a -> a`
is the identity.


## Material

- [Formalization](https://github.com/InitialTypes/Club/blob/master/lectures/parametricity/src/PredicativeF.agda) in Agda


## Bibliography

1. John C. Reynolds. [Types, Abstraction and Parametric Polymorphism](https://commie.club/papers/reynolds83:parametricity.pdf). IFIP Congress 1983, pp. 513–523.
2. Philip Wadler. [Theorems for Free!](https://home.ttic.edu/~dreyer/course/papers/wadler.pdf) FPCA 1989, pp. 347–359.


## Related Talks

1. Frederik Folkmar Ramcke, [Theorems for free](Abstracts.2018.TheoremsForFree)
2. Andrea Vezzosi, [Parametricity for Dependent Types](Abstracts.2018.ParametricityDTT)