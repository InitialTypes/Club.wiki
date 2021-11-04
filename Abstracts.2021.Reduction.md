# Reduction-based Normalization

*by Nachiappan Valliappan*

## Abstract

Normalization is typically achieved for terms in a language by reducing them in accordance with a set of re-write rules. What is reduction? What is a re-write rule? How does one implement a normalizer using reduction? Why would anybody implement a normalizer (let alone using reduction)? The goal of this session is to answer these questions, and provide a recap on reduction-based normalization (*) and basic concepts in term rewriting. We will use a language for simple arithmetic expressions as the object of study and implement a normalizer for it in Agda. 

(*) Often simply called "normalization". The emphasis "reduction-based" goes to highlight the difference from the so-called "reduction-free" technique Normalization-by-Evaluation.

## References

- Franz Baader and Tobias Nipkow, [Term Rewriting and All That (Chapters 1-3)](https://www.cambridge.org/core/books/term-rewriting-and-all-that/71768055278D0DEF4FFC74722DE0D707)
- Ronald Garcia, [Reduction (or Contextual) Semantics](https://www.cs.ubc.ca/~rxg/cpsc509/05-reduction.pdf)

## Bibliography

- Olivier Danvy, [From Reduction-Based to Reduction-Free Normalization](https://link.springer.com/chapter/10.1007/978-3-642-04652-0_3)

## Exercises

- [Newman's Lemma](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/reduction/exercises/NewmansLemma.agda): Any locally confluent well-founded relation is confluent.