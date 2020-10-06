# Call-By-Push-Value (CBPV)

## Plan

In this session we will jointly read about the Call-By-Push-Value (CBPV) language. What is CBPV? To quote from Paul Levy's book [1]:

> Call-by-push-value is a programming language paradigm that, surprisingly, breaks down the call-by-value and call-by-name paradigms into simple primitives.

The aim of the session is to understand CBPV, its motivation and why it "subsumes" operationally and denotationally call-by-value and call-by-name lambda calculus with effects.  

To that matter, we will try to cover the following sections of Paul Levy's thesis [1]:

* Chapter 1: Introduction
  + Only Section 1.5 but not 1.5.4
* Chapter 2: Call-By-Value and Call-By-Name
  + Everything except Subsections 2.3.4, 2.6.3, 2.6.4, 2.6.5 and 2.7.5
* Chapter 3: Call-By-Push-Value: A Subsuming Paradigm
  + Sections 3.1, 3.2, 3.3.1, 3.5, 3.6 and 3.7

Ideally, everybody will have read and tried to understand the selected material in order to improve the discussion during the session.

## Example

The program

```
print "hello0";
let x be 3.
let y {- : U (nat → F nat) -} be thunk (print "hello1";
                                        λz.                      -- "pop z"
                                        print "we just popped"z;
                                        produce x+z).
print "hello2";
(print "hello3";
 7'                                                              -- "push 7"
 print "we just pushed 7";
 force y) to w.                                                  -- "... >>= λw. ..."
print "w is bound to"w;
produce w+5                                                      -- "return $ w+5"
```

of type `F nat` outputs

```
hello0
hello2
hello3
we just pushed 7
hello1
we just popped 7
w is bound to 10
```

(see Section 1.5.2 for the example program, Section 3.2 and Figure 3.1 for the syntax of basic/effect-free CBPV, Section 3.4 for the extended syntax of printing CBPV)

## Discussion

> A value _is_, a computation _does_.

> CBPV decomposes the [monad](Abstracts.2019.Monads) `T` of Moggi and Filinski into an adjunction `F ⊣ U`.

> The belief that the categorical semantics of functionspace in call-by-name are easy is a consequence of a longstanding bias (going back to Church) towards functionspace, at the expense of other connectives. Try formulating a categorical semantics for sum type in call-by-name.
> [..]
> The perception of CBN's mathematical superiority (CBN satisfies the η-law for functions) is actually due to the fact that function types have been considered more important, and hence received more attention, than sum types (CBN does not satisfy the η-law for booleans) or even ground types.

> Inside a _ground_ _CBN_ term, the only way to cause a subterm of type A → B to be evaluated is to apply it.

## Definitions

<dl>
<dt>value type (Section 1.5.4)</dt>
<dd>a type of the form <code>U B</code>, <code>∑<sub>i ∈ I</sub> A<sub>i</sub></code>, <code>𝟏</code>, or <code>A × A</code> for some computation type <code>B</code>, set of tags I, value types <code>A</code></dd>

<dt>computation type (Section 1.5.4)</dt>
<dd>a type of the form <code>F A</code>, <code>∏<sub>i ∈ I</sub> B<sub>i</sub></code>, or <code>A → B</code> for some value type <code>A</code>, set of tags I, computation types <code>B</code></dd>

<dt>η-law for booleans in the simply typed λ-calculus (Section 2.3.3)</dt>
<dd>the equation <code>Γ ⊢ M[N/z] = if N then M[true/z] else M[false/z]</code> for <code>Γ, z : bool ⊢ M : A</code> and <code>Γ ⊢ N : bool</code></dd>

<dt>reversible derivation (Section 2.3.4)</dt>
<dd>a derivation
<pre>
Γ, Δ<sub>1</sub> ⊢ A<sub>1</sub> ⋯ Γ, Δ<sub>n</sub> ⊢ A<sub>n</sub>
-----------------------
        Γ, Δ ⊢ C
</pre>

such that there are operations

* Θ : Tm(Γ, Δ<sub>1</sub>;A<sub>1</sub>) × ⋯ × Tm(Γ, Δ<sub>n</sub>;A<sub>n</sub>) → Tm(Γ, Δ;C)
* Θ' : Tm(Γ, Δ;C) → Tm(Γ, Δ<sub>1</sub>;A<sub>1</sub>) × ⋯ × Tm(Γ, Δ<sub>n</sub>;A<sub>n</sub>)

which are

1. natural in Γ
2. mutually inverse

with respect to the equational theory (for instance,

<pre>
 Γ, A ⊢ B      Γ ⊢ A  Γ ⊢ B       Γ, A, B ⊢ C      Γ, A ⊢ C  Γ, B ⊢ C
--------- →I   ------------ ×I   ------------ ×E   ------------------ +E
Γ ⊢ A → B        Γ ⊢ A × B       Γ, A × B ⊢ C         Γ, A + B ⊢ C
</pre>

are reversible derivations while the derivations

<pre>
Γ ⊢ A  Γ ⊢ A → B        Γ ⊢ A           Γ ⊢ B
---------------- →E   --------- +I<sub>l</sub>   --------- +I<sub>r</sub>
      Γ ⊢ B           Γ ⊢ A + B       Γ ⊢ A + B
</pre>

are not reversible)
</dd>

<dt>context (Definition 3, Definition 5)</dt>
<dd>a closed term C[] with zero or more occurrences of a hole []</dd>

<dt>ground context (Definition 3, Definition 5, Definition 20)</dt>
<dd>

* a context C[] of ground type (for CBV)
* a context C[] of ground type (for CBN)
* a context C[] of ground producer type (for CBPV)

</dd>

<dt>observational equivalence (Definition 4, Definition 6, Definition 20)</dt>
<dd>the relation M ≃ M' on terms M, M' in terms of a notion of observations m, terminal terms T, and evaluation M⇓(m,T)

* ∀ ground contexts C[], observations m, terminal terms T. C[M]⇓(m,T) ⇔ C[M']⇓(m,T) (at ground types)
* ∀ contexts C[], observations m. (∃ terminal term T. C[M]⇓(m,T)) ⇔ (∃ terminal term T'. C[M']⇓(m,T')) (at all types)
</dd>

<dt>ground type (Definition 14)</dt>
<dd>a type of the form <code>∑<sub>i ∈ I</sub> 𝟏</code> for some set of tags I (such as <code>bool = 𝟏 + 𝟏</code>)</dd>

<dt>producer type (Definition 14)</dt>
<dd>a type of the form <code>F A</code> for some value type <code>A</code></dd>

<dt>complex value (Section 4.2)</dt>
<dd>a term of the form <code>let x be V. W</code>, <code>pm V as { …, (i,x). W<sub>i</sub>, … }</code>, or <code>pm V as (x,y). W</code> where the <code>W</code> are values, that is a term pattern-matching into values (as opposed to computations; not allowed by basic CBPV)</dd>

<dt>functor representation (Definition 61)</dt>
<dd>an object V : 𝒞 (the "vertex") together with a family of bijections 𝒞(V,X) ≅ F(X) natural in X : 𝒞 for a set-valued functor F : 𝒞 → 𝐒𝐞𝐭</dd>

<dt>oblique morphism (Definition 110)</dt>
<dd>an element g ∈ O(X,<u>Y</u>) of a set-valued functor O : ℬ<sup>op</sup> × 𝒟 → 𝐒𝐞𝐭 such that all functors of the form O(-,<u>Y</u>) : ℬ<sup>op</sup> → 𝐒𝐞𝐭 for some <u>Y</u> : 𝒟 and O(X,-) : 𝒟 → 𝐒𝐞𝐭 for some X : ℬ are representable (corresponding to an adjunction from ℬ to 𝒟 given by the two representations)</dd>
</dl>

## Notes

<dl>
<dt>Parametrized Representability (Proposition 95)</dt>
<dd>Let H : 𝒞 × 𝒟 → 𝐒𝐞𝐭 be a set-valued functor such that for each X : 𝒞 the set-valued functor H(X,-) : 𝒟 → 𝐒𝐞𝐭 has a representation F(X) : 𝒟, n(X) : 𝒟(F(X),-) ≅ H(X,-), then F extends uniquely to a functor from 𝒞 to 𝒟<sup>op</sup> so as to make n a natural isomorphism between 𝒟(F(-),-) and H.</dd>
</dl>

## Bibliography

1. Paul Blain Levy. 2001. **["Call-By-Push-Value"](http://www.cs.bham.ac.uk/~pbl/papers/thesisqmwphd.pdf)**. [FAQ](https://www.cs.bham.ac.uk/~pbl/cbpv.html), [course notes](https://www.cs.bham.ac.uk/~pbl/mgsfastlam.pdf), [tutorial slides](https://www.cs.bham.ac.uk/~pbl/papers/cbpvefftt.pdf), [book](http://www.springer.com/computer/swe/book/978-1-4020-1730-8).
2. Paul Blain Levy. 2006. ["Call-By-Push-Value: Decomposing Call-By-Value and Call-By-Name"](https://www.cs.bham.ac.uk/~pbl/papers/hosc05.pdf).
3. Andreas Abel and Christian Sattler. 2019. ["Normalization by Evaluation for Call-By-Push-Value and Polarized Lambda-Calculus"](http://www.cse.chalmers.se/~abela/ppdp19.pdf).
4. Eugenio Moggi. 1991. ["Notions of Computation and Monads"](https://person.dibris.unige.it/moggi-eugenio/ftp/ic91.pdf).
5. Andrzej Filinski. 1996. ["Controlling Effects"](https://www.cs.cmu.edu/~rwh/theses/filinski.pdf).