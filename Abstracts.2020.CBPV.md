# Call-By-Push-Value

*by Andreas Abel*

## Abstract

This will be a talk about call-by-push-value.

The main reference is Paul Levy's PhD thesis <a
name="back-ref-1-a">[[1](#ref-1)]</a>.

Below is an excerpt of the abstract.

"Call-by-push-value (CBPV) is a new programming language paradigm,
based on the slogan “a value is, a computation does”. We claim that
CBPV provides the semantic primitives from which the call-by-value and
call-by-name paradigms are built…"

If you are curious on why to care about CBPV, check out the FAQ <a
name="back-ref-1-b">[[1](#ref-1)]</a>.

## Notes

1. Motivation: Lazy effects

   ```Haskell
   foo :: a -> IO a
   foo = do
     putStrLn "function"
     \ a -> do
        putStrLn "argument"
        return a
   ```

2. Introduction to monads and monad algebras (see
   [Hutton.hs](https://github.com/InitialTypes/Club/blob/master/lectures/cbpv/Hutton.hs)
   and [Chapter 5](https://math.jhu.edu/~eriehl/context.pdf#page=171),
   in particular
   [&sect;5.2](https://math.jhu.edu/~eriehl/context.pdf#page=176) and
   [&sect;5.4](https://math.jhu.edu/~eriehl/context.pdf#page=186), in
   Emily Riehl's book <a name="back-bib-6">[[6](#bib-6)]</a>)

3. Frank Pfenning's lecture notes <a
   name="back-bib-3">[[3](#bib-3)]</a> give, starting at natural
   deduction, a polarization of formulas that yields the CBPV
   calculus. Formulas are separated into positive or _value_ types
   that can serve as hypotheses (and also as conclusion) and negative
   or _computation_ types that can only serve as conclusion.  The
   positive formulas are disjoint sums (tagged unions) and eager
   tuples, both with sequent-style elimination rules (i.e., pattern
   matching), plus embedding of negative formulas which is interpreted
   as _thunking_. The negative formulas are function types and lazy
   tuples (record types), both with natural-deduction style
   elimination rules. Note that the domain of a function type is
   positive, since it serves as hypothesis in the typing of the
   function body. Further, positive types are embedded into negative
   types, interpreted as the _monad_ with elimination via _bind_.

   The lecture notes argue how the CBPV calculus arises necessarily
   from the polarization of formulas and the decision that only
   positive formulas can play the role of hypotheses.

## References

1. <a name="ref-1">^</a> [<sup>a</sup>](#back-ref-1-a)
   [<sup>b</sup>](#back-ref-1-b) Paul Blain
   Levy. 2001. Call-By-Push-Value. [Thesis](https://www.cs.bham.ac.uk/~pbl/papers/thesisqmwphd.pdf),
   [FAQ](https://www.cs.bham.ac.uk/~pbl/cbpv.html).

## Bibliography

1. Paul Blain Levy. 2006. Call-By-Push-Value: Decomposing
   Call-By-Value and Call-By-Name. HOSC
   [paper](https://www.cs.bham.ac.uk/~pbl/papers/hosc05.pdf).
2. Paul Blain Levy. 2016. A Tutorial on
   Call-By-Push-Value. [Slides](https://www.cs.bham.ac.uk/~pbl/papers/cbpvefftt.pdf).
3. <a name="bib-3">[^](#back-bib-3)</a> Frank Pfenning. 2016. 15-816
   Substructural Logics:
   Call-by-Push-Value. [Notes](https://www.cs.cmu.edu/~fp/courses/15816-f16/lectures/21-cbpv.pdf).
4. Andreas Abel and Christian Sattler. 2019. Normalization by
   Evaluation for Call-By-Push-Value and Polarized
   Lambda-Calculus. PPDP
   [paper](http://www.cse.chalmers.se/~abela/ppdp19.pdf).
5. Andreas Abel. 2020. Graded
   Call-By-Push-Value. [Preprint](http://www.cse.chalmers.se/~abela/popl21.pdf).
6. <a name="bib-6">[^](#back-bib-6)</a> Emily
   Riehl. 2015&ndash;2016. Category Theory in
   Context. [Book](http://www.math.jhu.edu/~eriehl/context.pdf).
