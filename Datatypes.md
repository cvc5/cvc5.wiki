# Table of Contents
1. [Logic](#logic)
2. [Syntax](#syntax)
3. [Semantics](#semantics)
4. [Example Declarations](#example-declarations)
5. [Examples](#examples)
6. [Parametric Datatypes](#parametric-datatypes)
7. [Tuples](#tuples)
8. [Codatatypes](#codatatypes)
9. [Syntax/API](#syntax-api)

<a name="logic"> </a>
## Logic

To enable CVC4's decision procedure for datatypes, include "DT" in the logic:

```
 (set-logic QF_UFDT)
```

Alternatively, use the "ALL_SUPPORTED" logic:

```
 (set-logic ALL_SUPPORTED)
```

<a name="syntax"></a>
## Syntax

CVC4 supports the following syntax for declaring mutually recursive blocks of
datatypes in *.smt2 input files in the smt lib 2.6 format:

```
 (declare-datatypes ((D1 n1)...(Dk nk))
   (((C1 (S1 T1)....(Si Ti))...(Cj .... ))
    ...
    ((....) ... (....)))
```
where D1...Dk are datatype types, C1...Cj are the constructors for datatype D1, S1....Si are the selectors (or "destructors") of constructor C1, and each T1...Ti is a previously declared type or one of D1...k. The symbols U1...Un are type parameters (fresh symbols). The numbers n1...nk denote the number of type parameters for the datatype, where 0 is used for non-parametric datatypes.

In addition to declaring symbols for constructors and selectors, the above command also adds tester (or "discriminator") indexed symbols of the form (_ is C) for each constructor C, which are unary predicates which evaluate to true iff their argument has top-symbol C.

CVC4 also supports datatypes in its [native format](https://github.com/CVC4/CVC4/wiki/CVC4-Native-Input-Language#inductive-data-types).

<a name="semantics"></a>
## Semantics

The decision procedure for inductive datatypes can be found [here](http://homepage.cs.uiowa.edu/~tinelli/papers/BarST-JSAT-07.pdf).

<a name="example-declarations"></a>
## Example declarations

An enumeration:
```
 (declare-datatypes ((Color 0))
   (((Red) (Black))))
```
A List of Int with "cons" and "nil" as constructors:
```
 (declare-datatypes ((list 0))
   (((cons (head Int) (tail list)) (nil))))
```
A parametric List of T's:
```
 (declare-datatypes ((list 1))
   ((par (T) ((cons (head T) (tail (list T))) (nil)))))
```
Mutual recursion:
```
 (declare-datatypes ((list 0) (tree 0))
   (((cons (head tree) (tail list)) (nil))
    ((node (data Int) (children list)))))
```
A (non-recursive) record type:
```
 (declare-datatypes ((record 0))
   (((rec (fname String) (lname String) (id Int)))))
```

<a name="examples"></a>
## Examples
```
(declare-datatypes ((list 0))
   (((cons (head Int) (tail list)) (nil))))
 (declare-fun a () list)
 (declare-fun b () list)
 (assert (and (= (tail a) b) (not ((_ is nil) b)) (> (head b) 0)))
 (check-sat)
```
```
 (declare-datatypes ((record 0))
   (((rec (fname String) (lname String) (id Int)))))
 (declare-const x record)
 (assert (and (= (fname x) "John") (= (lname x) "Smith")))
 (check-sat)
```
<a name="parametric-datatypes"></a>
## Parametric Datatypes

Instances of parametric datatypes must have their arguments instantiated with concrete types. For instance, in the example:
```
 (declare-datatypes ((list 1)) ((par (T) (cons (head T) (tail (list T))) (nil))))
```
To declare a list of Int, use the command:
```
 (declare-fun f () (list Int))
```
Use of constructors that are ambiguously typed must be cast to a concrete type, for instance all occurrences of "nil" for the above datatype must be cast with the syntax:
```
 (as nil (list Int))
```
<a name="tuples"></a>
## Tuples

Tuples are a particular instance of an inductive datatype. CVC4 supports special syntax for tuples as an extension of the SMT-LIB version 2 format. For example:
```
 (declare-fun t () (Tuple Int Int))
 (assert (= ((_ tupSel 0) t) 3))
 (assert (not (= t (mkTuple 3 4))))
```

<a name="codatatypes"></a>
## Codatatypes

CVC4 also supports co-inductive datatypes, as described [here](http://homepage.cs.uiowa.edu/~ajreynol/cade15.pdf). The syntax for declaring mutually recursive coinductive datatype blocks is identical to inductive datatypes, except that "declare-datatypes" is replaced by "declare-codatatypes". For example, the following declares the type denote streams of Int:
```
 (declare-codatatypes ((stream 0))
   (((cons (head Int) (tail stream)))))
```

<a name="syntax-api"></a>
## Syntax/API


|              | CVC language              | SMTLIB language                        | C++ API                                                                                                                         |
|:-------------|:--------------------------|:---------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| Logic string | Not needed                | (set-logic QF_**DT**)                  | smt.setLogic("QF_**DT**");                                                                                                      |
| Tuple Sort   | [<Sort_1>, ..., <Sort_n>] | (Tuple <Sort_1>, ..., <Sort_n>)        | CVC4::ExprManager::mkTupleType(std::vector<CVC4::Type>& types)                                                                  |
|              | t: **[INT, INT]**;        | (declare-fun t () **(Tuple Int Int)**) |  <p><code>std::vector&lt;Type&gt; types;</code><br /><code>types.push_back(em.mkIntegerType());</code><br /><code>types.push_back(em.mkIntegerType());</code><br /><code>em.<b>mkTupleType</b>( types );</code></p> |
|Tuple constructor|   **(t1, ..., tn)**|   (mkTuple t1, ..., tn) | <code>DatatypeType tt = em.mkTupleType(types);</code><p><code>const Datatype&amp; dt = tt.getDatatype();</code><br /><code>Expr c = dt[0].getConstructor();</code><br /><code>em.mkExpr(<b>kind::APPLY_CONSTRUCTOR</b>, c, t1, ..., tn);</code>|
|Tuple selector|  **t.i** ((_ tupSel i) t)|    DatatypeType tt = em.mkTupleType(types);| <code>DatatypeType tt = em.mkTupleType(types);</code><br /><p><code>const Datatype&amp; dt = tt.getDatatype();</code><br /><code>Expr s = dt[0][i].getSelector();</code><br /><code>em.mkExpr(<b>kind::APPLY_SELECTOR</b>, s, t);</code>|
|Record Sort| [# f1:<Sort_1>, ..., fn:<Sort_n> #]| n/a| CVC4::ExprManager::mkRecordType(const Record&amp; r)|
||  t: **[#** fst:**INT**, snd:**INT]**;|   n/a|    <code>std::vector&lt; std::pair&lt;std::string, Type&gt; &gt; vec;</code><br /><p><code>vec.push_back(std::pair&lt;std::string, Type&gt;("fst",em.integerType());</code><br /><code>vec.push_back(std::pair&lt;std::string, Type&gt;("snd",em.integerType());</code><br /><code>Record r(vec);</code><br /><code>em.<b>mkRecordType</b>(r);</code></p>|
|Record constructor|  **(# f1 := t1, ..., fn := tn #)**   |n/a| <code>Record r(vec);</code><br /><p><code>DatatypeType tt = em.mkRecordType(r);</code><br /><code>const Datatype&amp; dt = tt.getDatatype();</code><br /><code>Expr c = dt[0].getConstructor();</code><br /><code>em.mkExpr(<b>kind::APPLY_CONSTRUCTOR</b>, c, t1, ..., tn);</code></p>|
|Record selector| **f1(t)**|   n/a|<code>Record r(vec);</code><br /><p><code>DatatypeType tt = em.mkRecordType(r);</code><br /><code>const Datatype&amp; dt = tt.getDatatype();</code><br /><code>Expr s = dt[0][i].getSelector();</code><br /><code>em.mkExpr(<b>kind::APPLY_SELECTOR</b>, s, t);</code></p>|
