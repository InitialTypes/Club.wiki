# Call-By-Push-Value (CBPV)

## Discussion

> A value _is_, a computation _does_.

> CBPV decomposes the [monad](Abstracts.2019.Monads) of Moggi and Filinski into an adjunction.

> The belief that the categorical semantics of functionspace in call-by-name are easy is a consequence of a longstanding bias (going back to Church) towards functionspace, at the expense of other connectives. Try formulating a categorical semantics for sum type in call-by-name.
> [..]
> The perception of CBN's mathematical superiority (CBN satisfies the η-law for functions) is actually due to the fact that function types have been considered more important, and hence received more attention, than sum types (CBN does not satisfy the η-law for booleans) or even ground types.

## Definitions

<dl>
<dt>ground type (Definition 14)</dt>
<dd>a type of the form ∑<sub>i ∈ I</sub> 𝟏 for some set of tags I (such as <code>bool = 𝟏 + 𝟏</code>)</dd>
</dl>

## Bibliography

1. Paul Blain Levy. 2001. ["Call-By-Push-Value"](http://www.cs.bham.ac.uk/~pbl/papers/thesisqmwphd.pdf). [FAQ](https://www.cs.bham.ac.uk/~pbl/cbpv.html), [course notes](https://www.cs.bham.ac.uk/~pbl/mgsfastlam.pdf), [book](http://www.springer.com/computer/swe/book/978-1-4020-1730-8).
2. Andreas Abel and Christian Sattler. 2019. ["Normalization by Evaluation for Call-by-Push-Value and Polarized Lambda-Calculus"](http://www.cse.chalmers.se/~abela/ppdp19.pdf).