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
* a rich [C++ API](http://cvc4.cs.stanford.edu/cvc4-builds/documentation/public/latest/) for embedding in other systems;
* model generation abilities;
* source compatibility with much of the CVC3 API via a "compatibility library";
* essentially no limit on its use for research or commercial purposes (see [license](https://github.com/CVC4/CVC4/blob/master/COPYING)).

## Web site ##

For more information and the latest news about CVC4, visit the [CVC4 web site](http://cvc4.cs.stanford.edu).

