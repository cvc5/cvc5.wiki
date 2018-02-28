# CVC4 #

CVC4 is an automatic theorem prover for [Satisifiability Modulo Theories (SMT)](http://en.wikipedia.org/wiki/Satisfiability_Modulo_Theories) (for a more formal introduction to SMT see the following book chapter [Satisfiability Modulo Theories](https://cs.stanford.edu/~barrett/pubs/BSST09.pdf)). Technically, it is an automated validity checker for a many-sorted (i.e., typed) first-order logic with built-in theories.
It can be used to prove the validity (or, dually, the satisfiability) of a formula with respect to several built-in logical theories and their combination.

CVC4 currently has support for the following theories:
* equality over free (aka uninterpreted) function and predicate symbols
* real and integer linear arithmetic
* bit-vectors
* arrays
* tuples
* records
* user-defined inductive [[Datatypes|datatypes]]
* [[Strings|strings]]
* [[Sets|finite sets]]
* [[Separation Logic|separation logic]]

CVC4 has a wide variety of features including:

* support for quantifiers through heuristic instantiation;
* an interactive text-based interface;
* a rich [C++ API](http://cvc4.cs.stanford.edu/downloads/builds/documentation/public/latest-unstable) for embedding in other systems;
* model generation abilities;
* source compatibility with much of the CVC3 API via a "compatibility library";
* essentially no limit on its use for research or commercial purposes (see [license](https://github.com/CVC4/CVC4/blob/master/COPYING)).


## Web site ##

For more information and the latest news about CVC4, visit the [CVC4 web site](http://cvc4.cs.stanford.edu).


## Architecture ##

See the [CVC4 tool paper](http://dl.acm.org/citation.cfm?id=2032319).

* **Arithmetic**
  - CVC4 solves linear real arithmetic using an implementation of [Simplex for DPLL(T)](http://link.springer.com/chapter/10.1007%2F11817963_11?). For a more complete introduction see the [tech report](http://yices.csl.sri.com/sri-csl-06-01.pdf).
  - The linear arithmetic module includes heuristics from [Section 2.5 of Alberto Griggio's thesis](http://eprints-phd.biblio.unitn.it/166/2/thesis.pdf) and a few currently unpublished ones.
  - Integers are currently handled by first solving the real relaxation of the constraints, and then using a combination of [Cuts from Proofs](http://www.cs.wm.edu/~idillig/cav2009.pdf) and branching to ensure integer solutions.  This approach and the equational solver  used are described in [A Practical Approach to Satisfiability Modulo Linear Integer Arithmetic](https://es.fbk.eu/people/griggio/papers/jsat12.pdf).
  - A technical report is planned to explain a number of small details and extensions including analysis to improve simplex's conflicts, handling disequalities, supporting model generation in CVC4's combination framework, heuristically propagating equalities over sharing terms, tableau row based propagation, and terminating simplex with unknown.
  - Non-linear arithmetic support is currently rudimentary to non-existent. In CVC4 v1.0, non-linearity is handled by abstracting monomials as unique new variables.  We plan on implementing [Solving Non-Linear Arithmetic](http://cs.nyu.edu/~dejan/papers/jovanovic-ijcar2012.pdf) this spring.
* **Arrays**
  - Arrays are implemented in a manner inspired by the [Generalized, efficient array decision procedures](http://research.microsoft.com/en-us/um/people/leonardo/files/fmcad09.pdf) paper with a few major modifications.
* **Bitvectors**
  - Bitvectors is implemented primarily via a lazy schema for bitblasting. See [Anders Franzen's thesis chapter 3](http://eprints-phd.biblio.unitn.it/345/).
* **Combination**
  - Theory combination is based on the care graph framework described in both [Being careful about theory combination](http://cs.nyu.edu/~dejan/papers/jovanovic-fmsd2012.pdf) and [Sharing is Caring: Combination of Theories](http://cs.nyu.edu/~dejan/papers/jovanovic-frocos2011.pdf).
* **Datatypes**
  - CVC4 implements [An Abstract Decision Procedure for a Theory of Inductive Data Types](http://homepage.cs.uiowa.edu/~tinelli/papers/BarST-JSAT-07.pdf).
  - This procedure has been extended to incorporate coinductive datatypes [http://homepage.cs.uiowa.edu/~ajreynol/cade15.pdf].
* **Quantifiers**
  - E-matching and conflict-based quantifier instantiation [http://homepage.cs.uiowa.edu/~ajreynol/fmcad14.pdf].
  - Finite model finding [http://homepage.cs.uiowa.edu/~ajreynol/thesis.pdf].
  - Techniques for finding counterexamples for conjectures in the presence of recursive functions [http://homepage.cs.uiowa.edu/~ajreynol/ijcar16a.pdf].
  - Automated induction for datatypes [http://homepage.cs.uiowa.edu/~ajreynol/vmcai15.pdf].
  - A decision procedure for quantified linear arithmetic with one alternation [http://homepage.cs.uiowa.edu/~ajreynol/report-inst-la15.pdf].
  - Support for syntax-guided synthesis, as described in [http://homepage.cs.uiowa.edu/~ajreynol/cav15a.pdf].
* **SAT Solver**
  - The main sat solver is based on [minisat v2.2.0](http://minisat.se/).
  - Additionally, we (optionally, and enabled by default for certain theories) use non-clausal analysis to cut down search space of minisat. For more details see the article [A branching heuristic in CVC4](http://cs.nyu.edu/~kshitij/articles/cvc4-branching-heuristic.pdf).
* **Separation Logic**
  - A decision procedure for a fragment quantifier-free separation logic containing negation, separation star and magic wand is implemented and can be composed with other decision procedures supported by CVC4.  For details see [A Decision Procedure for Separation Logic in SMT](http://homepage.divms.uiowa.edu/~ajreynol/atva16.pdf).
* **Sets**
  - Adaptation of tableau-based decision procedure described [here](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.10.5176).
* **Strings**
  - Original approach described in our [CAV 2014 paper: A DPLL(T) Theory Solver for a Theory of Strings and Regular Expressions](http://www.cs.stanford.edu/~barrett/pubs/LRT+14.pdf).
  - Decision procedure for regular memberships with length [http://homepage.cs.uiowa.edu/~ajreynol/frocos15.pdf].
* **Uninterpreted functions**
  - UF (without cardinality) is handled in a manner inspired by [Simplify's tech report](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.70.1745).
  - UF + cardinality is described [this presentation](http://www.divms.uiowa.edu/~ajreynol/pres-fmf12.pdf) and is used for finite model finding.
