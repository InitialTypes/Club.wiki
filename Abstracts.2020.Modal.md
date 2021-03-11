# Modal λ-Calculi: <span style="color:red">Fitch</span> vs. <span style="color:blue">Dual-Context</span> Style (AKA “The Fight”)

*by Carlos Tomé (🔵) and Nachiappan Valliappan (🟥)*

## Abstract

Modal logic is an extension of propositional logic with one or more
modal operators `□`, `◇`,… sending a proposition `A` to a new
proposition `□ A`, `◇ A`,…. Similar to how the simply-typed λ-calculus
(STLC) corresponds to propositional logic via the [Curry–Howard
correspondence](https://en.wikipedia.org/wiki/Curry–Howard_correspondence)
[<a name="wadler15-1">[1](#wadler15)</a>], there are extensions of
STLC that correspond to various modal logics, known as _modal type
theories_. One such extension is _Moggi's metalanguage_ [<a
name="moggi91-1">[11](#moggi91)</a>, [Table
9](https://person.dibris.unige.it/moggi-eugenio/ftp/ic91.pdf#page=20)],
which was mentioned in [Carlos' talk](Abstracts.2020.Monads) on the
semantics of computations a few weeks ago.

Modal type theories have gained traction in the last few years mainly
in two different formulations. On the one hand, we have Fitch-style
[<a name="clouston18-1">[2](#clouston18)</a>, <a
name="fitch52-1">[3](#fitch52)</a>] modal calculi, which have been
used for reactive functional programming [<a
name="bahrgem19-1">[4](#bahrgem19)</a>] and programming coinductive
types [<a name="birkedalbcgsv19-1">[5](#birkedalbcgsv19)</a>], among
others.  On the other hand, dual-context calculi [<a
name="kavvos20-1">[10](#kavvos20)</a>] have found applications in
staged computation [<a name="daviesp01-1">[6](#daviesp01)</a>],
information flow control (IFC) [<a
name="miyamoto04-1">[7](#miyamoto04)</a>], and region-based memory
management [<a name="toftebeh01-1">[8](#toftebeh01)</a>], for
instance.

In this session, we will present the basic parts of these two very
different modal calculi highlighting their differences and
commonalities. We won't assume familiarity with modal logic, and will
begin the session by briefly introducing its [_possible worlds
semantics_](https://plato.stanford.edu/entries/logic-modal/#PosWorSem). This
may look familiar to those of you who attended [Andreas'
talk](Abstracts.2020.NbE.CBPV) on normalization by evaluation last
week (more specifically, see [slides
12–14](http://www.cse.chalmers.se/~abela/talkTYPES2019.pdf#page=12) in
[<a name="abel19-1">[9](#abel19)</a>]).

## Resources

1. Nachiappan Valliappan. 2021. [An Implementation of Fitch-Style
   Intuitionistic K in Agda](https://github.com/nachivpn/k).
2. Carlos Tomé and Nachiappan Valliappan. 2021. [Talk recording](https://www.youtube.com/watch?v=4kve-1VJEDE).

## References

1. <a name="wadler15">[^](#wadler15-1)</a> Philip
   Wadler. 2015. [Propositions as
   Types](http://dx.doi.org/10.1145/2699407).
2. <a name="clouston18">[^](#clouston18-1)</a> Ranald
   Clouston. 2018. [Fitch-Style Modal Lambda
   Calculi](https://doi.org/10.1007/978-3-319-89366-2_14).
3. <a name="fitch52">[^](#fitch52-1)</a> Frederic Brenton
   Fitch. 1952. Symbolic logic, an introduction.
4. <a name="bahrgem19">[^](#bahrgem19-1)</a> Patrick Bahr, Christian
   Graulund, and Rasmus Ejlers Møgelberg. 2019. [Simply RaTT: a
   fitch-style modal calculus for reactive programming without space
   leaks](https://doi.org/10.1145/3341713).
5. <a name="birkedalbcgsv19">[^](#birkedalbcgsv19-1)</a> Lars
   Birkedal, Ales Bizjak, Ranald Clouston, Hans Bugge Grathwohl, Bas
   Spitters, and Andrea Vezzosi. 2019. [Guarded Cubical Type
   Theory](https://doi.org/10.1007/s10817-018-9471-7).
6. <a name="daviesp01">[^](#daviesp01-1)</a> Rowan Davies and Frank
   Pfenning. 2001. [A modal analysis of staged
   computation](https://doi.org/10.1145/382780.382785).
7. <a name="miyamoto04">[^](#miyamoto04-1)</a> Kenji Miyamoto and
   Atsushi Igarashi. 2004. [A Modal Foundation for Secure Information
   Flow](http://www.fos.kuis.kyoto-u.ac.jp/~igarashi/papers/pdf/modal-FCS04.pdf). FCS04
   [slides](https://www.cse.chalmers.se/~andrei/FCS04/miyamoto.pdf).
8. <a name="toftebeh01">[^](#toftebeh01-1)</a> Mads Tofte, Lars
   Birkedal, Martin Elsman, and Niels Hallenberg. 2001. [A
   Retrospective on Region-Based Memory
   Management](https://doi.org/10.1023/B:LISP.0000029446.78563.a4).
9. <a name="abel19">[^](#abel19-1)</a> Andreas
   Abel. 2019. [Normalization by Evaluation for Call-by-Push-Value —
   Towards a Modal-Logical Reconstruction of
   NbE](http://www.cse.chalmers.se/~abela/talkTYPES2019.pdf).
10. <a name="kavvos20">[^](#kavvos20-1)</a> Georgios Alexandros
    Kavvos. 2020. [Dual-Context Calculi for Modal
    Logic](https://doi.org/10.23638/LMCS-16(3:10)2020).
11. <a name="moggi91">[^](#moggi91-1)</a> Eugenio
    Moggi. 1991. [Notions of computation and
    monads](https://person.dibris.unige.it/moggi-eugenio/ftp/ic91.pdf).

## Bibliography

1. <a name="kavvos16"></a> Georgios Alexandros Kavvos. 2016–?. [The
   Many Worlds of Modal λ-calculi: I. Curry-Howard for Necessity,
   Possibility and Time](https://arxiv.org/abs/1605.08106).
