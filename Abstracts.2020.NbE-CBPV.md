# From Normalization by Evaluation to Call-By-Push-Value

*2021-02-25 by Andreas Abel*

## Abstract

In this talk, we study Normalization by Evaluation (NbE) for the
simply-typed lambda calculus (STLC) with weak coproducts (disjoint sum type
without η-equality).

_Normalization by evaluation_ aims to use a standard interpreter for
STLC combined with a _reification_ or _read-back_ function from values
to normal forms.

A function _f_ is reified to a λ-abstraction _λxt_, but how to obtain
the body _t_?  It is the reification of _f(u)_ where the "unknown"
value _u_ is a _reflection_ of the variable _x_.  The value space thus
needs to include unknowns that represent free variables and can be
read-back as such.  A systematic solution is to interpret types not
simply as sets of values, but as context-indexed sets monotone in the
context (presheaves).  Monotonicity, i.e., going to a larger contexts,
makes room for so-far unused variables that cannot be confused with
the existing variables.

One topic of the talk will be the distinction of types that need to be
interpreted as presheaves and those that can simply be context-indexed
sets, and a _comonad_ □ that mediates between them.  We will recognize
that all presheaves are coalgebras for □.

Normalization of variants (disjoint sums) poses an additional problem:
case distinctions will get stuck on _unknown_ scrutinees.  Thus,
values will in general be _case-trees_ splitting on a couple of
unknowns before giving a value in each case.  Case trees form a
_monad_ ◇ and the interpreter will consequently be a monadic
interpreter.

A second topic of the talk will be the identification of types that
are algebras for the monad ◇.  Reviewing the grammar for □-coalgebras
and ◇-algebras we rediscover the polarization of the types of
call-by-push-value (CBPV).

Finally, we look at different embeddings of the STLC into CBPV and how
this gives us different flavors of NbE: standard call-by-name NbE,
call-by-value NbE, and "optimal" NbE.

## Material

- TYPES'19 slides  <a name="back-types19slides">[[2](#types19slides)]</a>
- PPDP'19 paper    <a name="back-ppdp19">[[1](#ppdp19)]</a>
- Agda code        <a name="back-ppdp19agda">[[3](#ppdp19agda)]</a>

## References

1. <a name="ppdp19">[^](#back-ppdp19)</a>
   Andreas Abel and Christian Sattler. 2019.
   Normalization by Evaluation for
   Call-By-Push-Value and Polarized Lambda-Calculus.
   PPDP 2019 [paper](http://www.cse.chalmers.se/~abela/ppdp19.pdf).

2. <a name="types19slides">[^](#back-types19slides)</a>
   Andreas Abel and Christian Sattler. 2019.
   Normalization by Evaluation for
   Call-By-Push-Value and Polarized Lambda-Calculus.
   TYPES 2019 [talk](http://www.cse.chalmers.se/~abela/talkTYPES2019.pdf).

3. <a name="ppdp19agda">[^](#back-ppdp19agda)</a>
   Andreas Abel. 2019.
   Normalization by Evaluation for
   Call-By-Push-Value.
   Agda [code](https://github.com/andreasabel/ipl/blob/master/src-cbpv/NfCBPV.agda).
