# Subtyping and Bidirectional Type Checking in STLC

*by Sandro Stucki*

## Summary

We roughly covered the following:
 - syntax, typing and subtyping rules of STLC (+ base type (`b`)) + top type (`⊤`) + bottom type (`⊥`) + subtyping relation (`<:`);
 - how the presence of subtyping (specifically the subsumption rule) complicates the meta-theory of this calculus: illustrated via the example of the *subject reduction* property, which needs the additional "generation" and "subtyping inversion" lemmas;
 - a more algorithmic presentation: bidirectional type checking + subtyping;
 - some sketches of how to interpret subtyping via coercions in a CCC.

## Resources

The [handwritten notes](https://raw.githubusercontent.com/InitialTypes/Club/master/lectures/subtyping/20201210-Subtyping.pdf) produced by Sandro during the lecture.

## References

1. Benjamin C. Pierce: [Types and Programming Languages](https://mitpress.mit.edu/books/types-and-programming-languages).
   2002. This is the definitive guide to type systems. Chapters 15
   Subtyping and 16 Metatheory of Subtyping in section III Subtyping
   are especially relevant.
2. Wikipedia: [Simply Typed Lambda Calculus](https://en.wikipedia.org/wiki/Simply_typed_lambda_calculus).
   Section [Alternative Syntaxes](https://en.wikipedia.org/wiki/Simply_typed_lambda_calculus#Alternative_syntaxes)
   contains a short but intuitive presentation of bidirectional type
   checking.
3. Conor McBride: [I Got Plenty o' Nuttin'](https://doi.org/10.1007/978-3-319-30936-1_12).
   2016. This more advanced treatment of bidirectional type checking
   covers dependent types and much more. Also available from Conor's
   website [here](https://personal.cis.strath.ac.uk/conor.mcbride/PlentyO-CR.pdf).
