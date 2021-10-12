# Some Remarks about Impredicativity

_by Thierry Coquand_

## Abstract

I will try to present the calculus that I designed in 1984–85, inspired by the works of de Bruijn, Girard and Martin-Löf, and what were the main problems at the time. I will compare it to the system of Frege, and explain how it provides a uniform notation for terms and proofs in higher-order logic (<code>∀<sub>t</sub> : (t ⟶ ο) ⟶ ο</code> with <code>t ::= ι</code> extended by not just <code>t ::= ... | ο | ι → t</code> but by <code>t ::= ... | ο | t<sub>1</sub> → t<sub>2</sub></code>) and proofs of parametricity. I will also explain how it was possible to represent inductive definitions. Next, I will connect it with the work about  paradoxes in type theory and how this suggested the extension with universes. If time allows, I will explain what were the problems with an encoding of inductive data types, and why this was extended with primitive inductive definitions.

## Resources

- [Video recording](https://www.youtube.com/watch?v=6Ao9zXwyteY)
- [Slides](https://github.com/InitialTypes/Club/blob/master/lectures/some-remarks-about-impredicativity.pdf)

## Bibliography
0. Thierry Coquand: [Some remarks on dependent type theory](https://www.cse.chalmers.se/~coquand/v1.pdf)
1. Wikipedia: [Frege's Begriffsschrift](https://en.wikipedia.org/wiki/Begriffsschrift)
2. Steven Fortune, Daniel Leivant, Michael O'Donnell: [The Expressiveness of Simple and Second-Order Type Structures](https://doi.org/10.1145/322358.322370) (1983)
3. N.G. de Bruijn: [AUTOMATH, A Language for Mathematics](https://www.win.tue.nl/automath/archive/pdf/aut030.pdf) (1973)
4. Thierry Coquand: [Type Theory](https://plato.stanford.edu/entries/type-theory) in The Stanford Encyclopedia of Philosophy (2006, 2018)
5. Thierry Coquand: [An Analysis of Girard's Paradox](https://hal.inria.fr/inria-00076023) (1986)
6. Thierry Coquand: [Metamathematical Analysis of a Calculus of Constructions](http://www.cse.chalmers.se/~coquand/meta.pdf)
7. Alexandre Miquel: [Le Calcul des Constructions implicite — Syntaxe et Sémantique](https://www.fing.edu.uy/~amiquel/publis/these.pdf) (2001)
8. Frank Pfenning, Christine Paulin-Mohring: [Inductively Defined Types in the Calculus of Constructions](https://doi.org/10.1007/BFb0040259) (1989)
9. Jean-Philippe Bernardy, Patrik Jansson, Ross Paterson: [Parametricity and Dependent Types](https://doi.org/10.1145/1863543.1863592) (2010)
