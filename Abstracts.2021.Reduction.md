# Reduction-based Normalization

*by Nachiappan Valliappan*

## Abstract

Normalization is typically achieved for terms in a language by reducing them in accordance with a set of rewrite rules. What is reduction? What is a rewrite rule? How does one implement a normalizer using reduction? Why would anybody implement a normalizer (let alone using reduction)? The goal of this session is to answer these questions, and provide a recap on reduction-based normalization (*) and basic concepts in term rewriting. We will use a language for simple arithmetic expressions as the object of study and implement a normalizer for it in Agda. 

(*) Often simply called "normalization". The emphasis "reduction-based" goes to highlight the difference from the so-called "reduction-free" technique Normalization-by-Evaluation.

## Code and Exercises

- [Code](https://github.com/InitialTypes/Club/blob/master/lectures/reduction/Nat.agda) from talk
- Exercise: [Prove](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/reduction/exercises/NewmansLemma.agda)
  [Newman's diamond
  lemma](https://en.wikipedia.org/wiki/Newman%27s_lemma): Any locally
  confluent well-founded relation is confluent.
- Exercise: Prove that a relation is confluent if and only if it satisfies the [Church-Rosser property](https://en.wikipedia.org/wiki/Confluence_(abstract_rewriting)#Church%E2%80%93Rosser_property).
- Exercise: Prove that a weakly normalizing and confluent relation need not be terminating (also called _strongly normalizing_ or _noetherian_). 

## References

- Franz Baader and Tobias Nipkow, [Term Rewriting and All That (Chapters 1-3)](https://www.cambridge.org/core/books/term-rewriting-and-all-that/71768055278D0DEF4FFC74722DE0D707)
- Ronald Garcia, [Reduction (or Contextual) Semantics](https://www.cs.ubc.ca/~rxg/cpsc509/05-reduction.pdf)

## Bibliography

- Olivier Danvy, [From Reduction-Based to Reduction-Free Normalization](https://link.springer.com/chapter/10.1007/978-3-642-04652-0_3)
- A. Jeremy J. Dick, [An Introduction to Knuth-Bendix Completion](https://doi.org/10.1093/comjnl/34.1.2)
- Gérard P. Huet, [Confluent Reductions: Abstract Properties and Applications to Term Rewriting Systems](https://doi.org/10.1145/322217.322230)
