This Style Guide is based on the [Google C++ Style
Guide](https://google.github.io/styleguide/cppguide.html).

# Header Files

## Self-Contained Headers

All header files should be self-contained. A header should have [header
guards](#the-define-guard) and include all other headers it needs.

In general, header files should contain declarations only.
The only exception to that rule are template functions and
[functions that can be inlined](#inline-functions).

A template that is explicitly instantiated for all relevant sets of template
arguments, or that is a private implementation detail of a class, is allowed to
be defined in the one and only .cpp file that instantiates the template.

Do not use the `using namespace` directive in header files.

## The #define Guard

All header files should have #define guards to prevent multiple inclusion. The
format of the symbol name should be
`__CVC4__<NAMESPACE>__...__<NAMESPACE>__<FILE>_H` (two underscores between
namespaces).

Example:

```
##ifndef __CVC4__THEORY__BV__THEORY_BV_H
##define __CVC4__THEORY__BV__THEORY_BV_H

namespace CVC4 {
namespace theory {
namespace bv {
...
} // namespace bv
} // namespace theory
} // namespace CVC4

##endif /* __CVC4__THEORY__BV__THEORY_BV_H */
```

For test classes. Unit test classes (under `test/unit/`) are implemented as
header files and do not need to be in a namespace, nor guarded by a
preprocessor macro. The idea is to keep them as simple and clean as possible,
so the tests can be easily read. They are special-purpose and compiled and
linked individually, so they don't need these protections.

## Forward Declarations

Avoid using forward declarations where possible.
Justify the use of forward declarations, e.g., significantly faster
compile time, cyclic dependencies.


## Inline Functions

All functions defined in a header file that are not template functions
should be functions that are likely to
be inlined by the compiler.
Note that a function that is defined entirely inside a class, struct or union
definition is
[implicitly an inline function](http://en.cppreference.com/w/cpp/language/inline).

As a basic rule, do not define functions in the header if they have more than
5 lines or contain loop or switch statements.
For every function that violates that rule, add a justification as a comment.

## Names and Order of Includes

Header files in CVC4 are to be declared as either private or public:
```
#include "cvc4_private.h"
```
or
```
#include "cvc4_public.h"
```

All header files declared as public are part of the public API of CVC4
and can not include private CVC4 header files.

Use the following order for readability and to avoid hidden dependencies:
1. cvc4_public.h or cvc4_private.h (before the [header guard](#the-define-guard)).
2. related header
3. C library headers
4. C++ library headers
5. other libraries' headers
6. your project's headers

For example, in `src/smt/smt_engine_check_proof.cpp`:

```
#include <fcntl.h>
#include <sys/stat.h>
#include <sys/types.h>
#include <unistd.h>

#include <cstdlib>
#include <cstring>
#include <fstream>
#include <string>

#include "base/configuration_private.h"
...
#include "util/statistics_registry.h"

...
namespace CVC4 {
...
} // namespace CVC4
```

Within each section the includes should be ordered *alphabetically*. Note that
older code might not conform to this rule and should be fixed when convenient.

You should include all the headers that define the symbols you rely upon,
except in the unusual case of forward declaration.
However, any includes present in the related header do not need to be included
again in the related.cpp (i.e., foo.cpp can rely on foo.h's includes).


# Scoping

## Namespaces


Everything in CVC4 should reside in the CVC4 namespace or a sub-namespace.      
Generally, the sub-namespace follows the module (and thus the source directory)
structure.
The name of a sub-namespace should contain lowercase letters only,
even for acronyms (e.g. `CVC4::smt`, `CVC4::main`, `CVC4::parser`).  
See also [Naming of Namespaces](#naming-namespaces).

Note that certain base types reside in namespace CVC4 directly instead of a
sub-namespace despite belonging to a module.
These base types are user-visible classes (such as `CVC4::Exception`),
core functionality classes, and utility classes from `src/util/`.

Terminate namespaces with comments as shown in the
[header guards example](#the-define-guard).

Always enclose functions and methods in the same namespace hierarchy that
they've been declared in.
Use `using` directives exclusively for importing other namespaces in source
files and only directly after the list of includes.

## Unnamed Namespaces and Static Variables

When definitions in a .cpp file do not need to be referenced outside that file,
place them in an unnamed namespace or declare them static.
Do not use either of these constructs in .h files.

## Nonmember, Static Member, and Global Functions

Prefer grouping functions with a namespace instead of using a class as if it
were a namespace. Static methods of a class should generally be closely related
to instances of the class or the class's static data.

For a header myproject/foo_bar.h, for example, write

```
namespace myproject {
namespace foo_bar {
void Function1();
void Function2();
}  // namespace foo_bar
}  // namespace myproject
```

instead of

```
namespace myproject {
class FooBar {
 public:
  static void Function1();
  static void Function2();
};
}  // namespace myproject
```

If you define a nonmember function and it is only needed in its .cpp file,
use internal linkage to limit its scope.

## Local Variables

Place a function's variables in the narrowest scope possible, and initialize
variables in the declaration.
Declare variables as close to the first use as possible.
Initialization should be used instead of declaration and assignment, e.g.:

```
int i;
i = f();      // Bad -- initialization separate from declaration.
```

```
int j = g();  // Good -- declaration has initialization.
```

```
std::vector<int> v;
v.push_back(1);  // Bad -- Prefer initializing using brace initialization.
v.push_back(2);
```

```
std::vector<int> v = {1, 2};  // Good -- v starts initialized.
```

There is one caveat: if the variable is an object, its constructor is invoked
every time it enters scope and is created, and its destructor is invoked every
time it goes out of scope.

```
// Inefficient implementation:
for (int i = 0; i < 1000000; ++i) {
  Foo f;  // My ctor and dtor get called 1000000 times each.
  f.DoSomething(i);
}
```

It may be more efficient to declare such a variable used in a loop outside that
loop:

```
Foo f;  // My ctor and dtor get called once each.
for (int i = 0; i < 1000000; ++i) {
  f.DoSomething(i);
}
```

## Static and Global Variables

Variables of class type with
[static storage](http://en.cppreference.com/w/cpp/language/storage_duration#Storage_duration)
should only be used sparely and their usage should be well justified. They
cause hard-to-find bugs due to indeterminate order of construction and
destruction.
The order in which class constructors and initializers for static variables are
called is only partially specified in C++ and can even change from build to
build, which can cause bugs that are difficult to find.

Likewise, global and static variables are destroyed when the program
terminates, regardless of whether the termination is by returning from main()
or by calling exit(). The order in which destructors are called is defined to
be the reverse of the order in which the constructors were called. Since
constructor order is indeterminate, so is destructor order.

# Classes

This section lists the main dos and don'ts you should follow when writing a
class.

## Naming

See [Naming of Classes](#naming-classes).

## Constructors

Do not call virtual methods in constructors because these calls will not get
dispatched to the subclass implementations.

Avoid initialization that can fail if you can't signal an error.

## Implicit Conversions

Implicit conversions allow an object of one type (called the *source type*) to
be used where a different type (called the *destination type*) is expected,
such as when passing an `int` argument to a function that takes a `double`
parameter.

Use implicit conversion operators sparely and only in well justified cases.
Prefer using the explicit keyword for conversion operators.

## Copyable and Movable Types

Support copying and/or moving if these operations are clear and meaningful for
your type. Otherwise, disable the implicitly generated special functions that
perform copies and moves.

If a class requires a user-defined destructor, a user-defined copy constructor,
a user-defined copy assignment operator, a user-defined move constructor,
or a user-defined move assignment operator, you should implement all of
them ([Rule of Five](http://en.cppreference.com/w/cpp/language/rule_of_three)).

## Structs vs. Classes

Use a `struct` only for passive objects that carry data; everything else is a
`class`.

## Inheritance

Composition is often more appropriate than inheritance.  When using
inheritance, make it `public`. If you want to do private inheritance, you
should be including an instance of the base class as a member instead.

Make your destructor `virtual` if necessary. If your class has virtual methods,
its destructor  should be virtual.

Explicitly annotate overrides of virtual functions or virtual destructors with
an `override` or (less frequently) `final` specifier.  Older (pre-C++11) code
will use the `virtual` keyword as an inferior alternative annotation. For
clarity, use exactly one of `override`, `final`, or `virtual` when declaring an
override.  Rationale: A function or destructor marked `override` or `final`
that is not an override of a base class virtual function will not compile, and
this helps catch common errors. The specifiers serve as documentation; if no
specifier is present, the reader has to check all ancestors of the class in
question to determine if the function or destructor is virtual or not.

## Operator Overloading

Overload operators judiciously. Define overloaded operators only if their
meaning is obvious, unsurprising, and consistent with the corresponding
built-in operators. Only overload built-in operators.

Certain operator overloads are inherently hazardous.  Overloading unary `&`
can cause the same code to have different meanings depending on whether the
overload declaration is visible. Overloads of `&&`, `||`, and `,` (comma)
cannot match the evaluation-order semantics of the built-in operators.

## Declaration Order

Declarations of class members should be organized as follows.
Members are declared in the following order:

1. Friend declarations
2. Types (typedefs and nested structs and classes)
3. Constants
4. Constructors, destructors, copy and move constructors and operators
5. Methods (static go before non-static methods)
6. Data members (static go before non-static data members)

A class definition should start with a `public` section,
followed by `protected`, then `private`.
Omit sections that would be empty.
Do not alternate between sections.


# Functions

## Parameter Ordering

When defining a function, prefer the following order is: inputs, then outputs.


## Write Short Functions

Prefer small and focused functions.


## Reference Arguments

**This section will be open for discussion on Wednesday Nov. 15.**

All parameters passed by reference must be labeled `const`.

**Definition:**

In C, if a function needs to modify a variable, the parameter must use a
pointer, e.g., `int foo(int *pval)`. In C++, the function can alternatively
declare a reference parameter: `int foo(int &val)`.


**Pros:**

- Defining a parameter as reference avoids ugly code like (*pval)++. Necessary
  for some applications like copy constructors. Makes it clear, unlike with
  pointers, that a null pointer is not a possible value.

**Cons:**

- References can be confusing, as they have value syntax but pointer semantics.

**Decision:**

Within function parameter lists all references must be `const`:

```
void Foo(const string &in, string *out);
```

In fact it is a very strong convention in Google code that input arguments are
values or const references while output arguments are pointers. Input
parameters may be const pointers, but we never allow non-const reference
parameters except when required by convention, e.g., `swap()`.

However, there are some instances where using const T* is preferable to const
T& for input parameters. For example:

- You want to pass in a null pointer.
- The function saves a pointer or reference to the input.

Remember that most of the time input parameters are going to be specified as
const T&. Using const T* instead communicates to the reader that the input is
somehow treated differently. So if you choose const T* rather than const T&, do
so for a concrete reason; otherwise it will likely confuse readers by making
them look for an explanation that doesn't exist.


## Default Arguments

Default arguments are banned on virtual functions, where they don't work
properly, and in cases where the specified default might not evaluate to the
same value depending on when it was evaluated. (For example, don't write
`void f(int n = counter++);`.)


# Ownership and Smart Pointers

Prefer to have single, fixed owners for dynamically allocated objects.
Prefer to transfer ownership with smart pointers.

**"Ownership"** is a bookkeeping technique for managing dynamically allocated
memory (and other resources). The owner of a dynamically allocated object is an
object or function that is responsible for ensuring that it is deleted when no
longer needed. Ownership can sometimes be shared, in which case the last owner
is typically responsible for deleting it. Even when ownership is not shared, it
can be transferred from one piece of code to another.

**"Smart" pointers** are classes that act like pointers, e.g. by overloading
the * and -> operators. Some smart pointer types can be used to automate
ownership bookkeeping, to ensure these responsibilities are met.
[std::unique_ptr](http://en.cppreference.com/w/cpp/memory/unique_ptr) is a
smart pointer type introduced in C++11, which expresses exclusive ownership of
a dynamically allocated object; the object is deleted when the std::unique_ptr
goes out of scope. It cannot be copied, but can be moved to represent ownership
transfer. [std::shared_ptr](http://en.cppreference.com/w/cpp/memory/shared_ptr)
is a smart pointer type that expresses shared ownership of a dynamically
allocated object. std::shared_ptrs can be copied; ownership of the object is
shared among all copies, and the object is deleted when the last
std::shared_ptr is destroyed.


If dynamic allocation is necessary, prefer to keep ownership with the code that
allocated it. If other code needs access to the object, consider passing it a
copy, or passing a pointer or reference without transferring ownership. Prefer
to use std::unique_ptr to make ownership transfer explicit. For example:

```
std::unique_ptr<Foo> FooFactory();
void FooConsumer(std::unique_ptr<Foo> ptr);
```

Do not design your code to use shared ownership without a very good reason. One
such reason is to avoid expensive copy operations, but you should only do this
if the performance benefits are significant, and the underlying object is
immutable (i.e. std::shared_ptr<const Foo>). If you do use shared ownership,
          prefer to use std::shared_ptr.

Never use std::auto_ptr. Instead, use std::unique_ptr.



# Other C++ Features

## Friends

We allow use of `friend` classes and functions, within reason.

Friends extend, but do not break, the encapsulation boundary of a class. In
some cases this is better than making a member public when you want to give
only one other class access to it. However, most classes should interact with
other classes solely through their public members.

## Exceptions

In the future we want CVC4 internals to be exception-free.

Do not use C++ exceptions internally.
Internal errors should be handled as such.
Use assertions (`Assert`) for internal contracts.
Use `AlwaysAssert` for serious errors in internal code that
should never occur and requires to abort execution. Do not
use `AlwaysAssert` in performance critical code,
use them sparingly.

Do not use `Assert(false)`. Use `Unrechable()` or an appropriate
condition for the assertion instead.

Only guard the public API with exceptions.
All exceptions should inherit from `CVC4::Exception`.

Do not use throw specifiers since they are deprecated in C++11.
Document exceptions that can be thrown.


## Run-Time Type Information (RTTI)

Do not use Run Time Type Information (RTTI)
such as `typeid` or `dynamic_cast`.

Decision trees based on type are a strong indication that your code is on the
wrong track.

```
if (typeid(*data) == typeid(D1)) {
  ...
} else if (typeid(*data) == typeid(D2)) {
  ...
} else if (typeid(*data) == typeid(D3)) {
...
```

Code such as this usually breaks when additional subclasses are added to the
class hierarchy. Moreover, when properties of a subclass change, it is
difficult to find and modify all the affected code segments.


## Casting


C++ introduced a different cast system from C that distinguishes the types of
cast operations.
The problem with C casts is the ambiguity of the operation; sometimes you are
doing a *conversion* (e.g., `(int)3.5`) and sometimes you are doing a
*cast* (e.g., `(int)"hello"`). Brace initialization and C++ casts can
often help avoid this ambiguity. Additionally, C++ casts are more visible when
searching for them.

Do not use C-style casts. Instead,
use C++-style casts like `static_cast<float>(double_value)`, or brace
initialization for conversion of arithmetic types like `int64 y = int64{1} <<
42`.
Do not use cast formats like `int y = (int)x` or `int y = int(x)` (but the
latter is okay when invoking a constructor of a class type).

- Use brace initialization to convert arithmetic types (e.g. `int64{x}`).  This
  is the safest approach because code will not compile if conversion can result
  in information loss.  The syntax is also concise.
- Use `static_cast` as the equivalent of a C-style cast that does value
  conversion, when you need to explicitly up-cast a pointer from a class to its
  superclass, or when you need to explicitly cast a pointer from a superclass
  to a subclass.  In this last case, you must be sure your object is actually
  an instance of the subclass.
- Use `const_cast` to remove the `const` qualifier (see
  [const](#use-of-const)).
- Use `reinterpret_cast` to do unsafe conversions of pointer types to and from
  integer and other pointer types. Use this only if you know what you are doing
  and you understand the aliasing issues.

See the [RTTI section](#Run-Time_Type_Information__RTTI_) for guidance on the
use of `dynamic_cast`.

## Preincrement and Predecrement

Use prefix form (`++i`) of the increment and decrement operators with iterators
and other template objects.
When the return value is ignored, the "pre" form (`++i`) is never less
efficient than the "post" form (`i++`), and is often more efficient.

## Use of const

We strongly recommend that you use `const` whenever it makes sense to
do so:

- If a function guarantees that it will not modify an argument passed by
  reference or by pointer, the corresponding function parameter should be a
  reference-to-const (`const T&`) or pointer-to-const (`const T*`),
  respectively.
- Declare methods to be `const` whenever possible. Accessors should almost
  always be `const`. Other methods should be const if they do not modify any
  data members, do not call any non-`const` methods, and do not return a
  non-`const` pointer or non-`const` reference to a data member.
- Consider making data members `const` whenever they do not need to be modified
  after construction.

## Integer Types

`<stdint.h>` defines types like `int16_t`, `uint32_t`, `int64_t`, etc. You
should always use those in preference to `short`, `unsigned long long` and the
like, when you need a guarantee on the size of an integer.

## Preprocessor Macros

Avoid defining macros, especially in headers; prefer inline functions, enums,
and `const` variables.  Name macros with the `CVC4_` prefix.

Exporting macros from headers (i.e. defining them in a header without
`#undef`ing them before the end of the header) is extremely strongly
discouraged. If you do export a macro from a header, it must have a globally
unique name. To achieve this, it must be named with a prefix consisting of your
project's namespace name (but upper case).

## 0 and nullptr/NULL

Use `0` for integers, `0.0` for reals, `nullptr` for pointers, and
`'\0'` for chars.

## sizeof

Prefer `sizeof(varname)` to `sizeof(type)`.

## auto

`auto` is permitted when it increases readability, particularly as described
below. Never initialize an `auto`-typed variable with a braced initializer
list.

Specific cases where `auto` is allowed or encouraged:

- (Encouraged) For iterators and other long/cluttery type names, particularly
  when the type is clear from context (calls to `find`, `begin`, or `end` for
  instance).
- (Allowed) When the type is clear from local context (in the same expression
  or within a few lines).  Initialization of a pointer or smart pointer with
  calls to `new` commonly falls into this category, as does use of `auto` in a
  range-based loop over a container whose type is spelled out nearby.
- (Allowed) When the type doesn't matter because it isn't being used for
  anything other than equality comparison.
- (Encouraged) When iterating over a map with a range-based loop (because it is
  often assumed that the correct type is `std::pair<KeyType, ValueType>`
  whereas it is actually `std::pair<const KeyType, ValueType>`). This is
  particularly well paired with local `key` and `value` aliases for `.first`
  and `.second` (often const-ref).
  ```
  for (const auto& item : some_map) {
    const KeyType& key = item.first;
    const ValType& value = item.second;
    // The rest of the loop can now just refer to key and value,
    // a reader can see the types in question, and we've avoided
    // the too-common case of extra copies in this iteration.
  }
  ```

## Lambda expressions

Lambda expressions are a concise way of creating anonymous function objects.
They're often useful when passing functions as arguments. For example:

```
std::sort(v.begin(), v.end(), [](int x, int y) {
  return Weight(x) < Weight(y);
});
```

They further allow capturing variables from the enclosing scope either
explicitly by name, or implicitly using a default capture. Explicit captures
require each variable to be listed, as either a value or reference capture:

```
int weight = 3;
int sum = 0;
// Captures `weight` by value and `sum` by reference.
std::for_each(v.begin(), v.end(), [weight, &sum](int x) {
  sum += weight * x;
});
```

Default captures implicitly capture any variable referenced in the lambda body,
including `this` if any members are used:

```
const std::vector<int> lookup_table = ...;
std::vector<int> indices = ...;
// Captures `lookup_table` by reference, sorts `indices` by the value
// of the associated element in `lookup_table`.
std::sort(indices.begin(), indices.end(), [&](int a, int b) {
  return lookup_table[a] < lookup_table[b];
});
```

Lambdas were introduced in C++11 along with a set of utilities
for working with function objects, such as the polymorphic
wrapper `std::function`.

Use lambda expressions where appropriate:

- Use lambda expressions where appropriate, with formatting as described
  [below](#formatting-lambda-expressions).
- Prefer explicit captures if the lambda may escape the current scope.  For
  example, instead of:

  ```
  {
    Foo foo;
    ...
    executor->Schedule([&] { Frobnicate(foo); })
    ...
  }
  // BAD! The fact that the lambda makes use of a reference to `foo` and
  // possibly `this` (if `Frobnicate` is a member function) may not be
  // apparent on a cursory inspection. If the lambda is invoked after
  // the function returns, that would be bad, because both `foo`
  // and the enclosing object could have been destroyed.
  ```

  prefer to write:

  ```
  {
    Foo foo;
    ...
    executor->Schedule([&foo] { Frobnicate(foo); })
    ...
  }
  // BETTER - The compile will fail if `Frobnicate` is a member
  // function, and it's clearer that `foo` is dangerously captured by
  // reference.
  ```

- Use default capture by reference ([&]) only when the lifetime of the lambda
  is obviously shorter than any potential captures.
- Use default capture by value ([=]) only as a means of binding a few variables
  for a short lambda, where the set of captured variables is obvious at a
  glance. Prefer not to write long or complex lambdas with default capture by
  value.
- Keep unnamed lambdas short.  If a lambda body is more than maybe five lines
  long, prefer to give the lambda a name, or to use a named function instead of
  a lambda.
- Specify the return type of the lambda explicitly if that will make it more
  obvious to readers, as with [`auto`](#auto).

## Template metaprogramming

Avoid complicated template programming.

Template metaprogramming often leads to extremely poor compiler time error
messages: even if an interface is simple, the complicated implementation
details become visible when the user does something wrong.

## C++11

We require a C++ compiler with C++11 support for CVC4 and we encourage the use
of libraries and language extensions.

## Nonstandard Extensions

Nonstandard extensions to C++ may not be used unless there is a good reason.
Instead of using the extensions directly, create a portability wrapper macro
(with a `CVC4_` prefix) that is appropriately guarded for compilers that do not
support the extension.

Example:
```
#ifdef __has_builtin
#if __has_builtin(__builtin_expect)
#define CVC4_PREDICT_FALSE(x) (__builtin_expect(x, false))
#else
#define CVC4_PREDICT_FALSE(x) x
#endif
#else
#define CVC4_PREDICT_FALSE(x) x
#endif
```

## Aliases

Public aliases are for the benefit of an API's user, and should be clearly
documented.

There are several ways to create names that are aliases of other entities:

```
typedef Foo Bar;
using Bar = Foo;
using other_namespace::Foo;
```

We prefer `using` instead of `typedef`.  Like other declarations, aliases
declared in a header file are part of that header's public API unless they're
in a function definition, in the private portion of a class, or in an
explicitly-marked internal namespace. Aliases in such areas or in .cpp files
are implementation details (because client code can't refer to them), and are
not restricted by this rule.

# Naming

## <a name="naming-namespaces"></a>Namespaces

The name of a namespace is uncapitalized (except for namespace `CVC4`),
and acronyms are all in lowercase letters,
e.g., `CVC4::smt`, `CVC4::main`, `CVC4::parser`.


## <a name="naming-classes"></a>Classes

Classes, and type names in general, are in CamelCase. There are exceptions to
this rule, however, where lower case names with embedded underscores are
acceptable:

- STL type names are not CamelCase, and when implementing traits and STL-like
  typedefs (iterators for instance), you should match the STL style as closely
  as possible:
  ```
  class Foo {
    class Item;
    typedef Item*       iterator;
    typedef const Item* const_iterator;
  };
  ```
  for low-level exception types (similar to STL's `bad_alloc`).
  However, for derived classes of `CVC4::Exception`, the names should be
  CamelCase.
- Low-level unions and structs may be in a similar lower case form, e.g.,
  `low_level_struct`.

Note that acronyms (SMT, CVC4) inside type names should generally be lowercase
after the first letter, such as in `CVC4::SmtEngine`. This is preferred to
SMTEngine or SMT_Engine, but use judgment on a case-by-case basis.


## Members

Data members are prefixed with `d_`, and are generally in lowerCamelCase
after the prefix, e.g.,
```
class Foo
{
  int d_thisIsAnInt;
};
```

Static members are prefixed with `s_`, and in lowerCamelCase after the prefix,
e.g.,
```
class Foo
{
  static int s_thisIsAStaticInt;
};
```

# Comments

Though a pain to write, comments are absolutely vital to keeping our code readable. The following rules describe what you should comment and where. But remember: while comments are very important, the best code is self-documenting. Giving sensible names to types and variables is much better than using obscure names that you must then explain through comments.

When writing your comments, write for your audience: the next contributor who will need to understand your code. Be generous — the next one may be you!

## Comment Style

Use either the // or /* */ syntax, as long as you are consistent.

You can use either the // or the /* */ syntax; however, // is much more common. Be consistent with how you comment and what style you use where.

## File Comments

Start each file with license boilerplate.

File comments describe the contents of a file. If a file declares, implements, or tests exactly one abstraction that is documented by a comment at the point of declaration, file comments are not required. All other files must have file comments.

### Legal Notice and Author Line

Every file should contain license boilerplate. Choose the appropriate boilerplate for the license used by the project (for example, Apache 2.0, BSD, LGPL, GPL).

If you make significant changes to a file with an author line, consider deleting the author line.

### File Contents

If a .h declares multiple abstractions, the file-level comment should broadly describe the contents of the file, and how the abstractions are related. A 1 or 2 sentence file-level comment may be sufficient. The detailed documentation about individual abstractions belongs with those abstractions, not at the file level.

Do not duplicate comments in both the .h and the .cpp. Duplicated comments diverge.


## Class Comments

Every non-obvious class declaration should have an accompanying comment that describes what it is for and how it should be used.

```
// Iterates over the contents of a GargantuanTable.
// Example:
//    GargantuanTableIterator* iter = table->NewIterator();
//    for (iter->Seek("foo"); !iter->done(); iter->Next()) {
//      process(iter->key(), iter->value());
//    }
//    delete iter;
class GargantuanTableIterator {
  ...
};
```

The class comment should provide the reader with enough information to know how and when to use the class, as well as any additional considerations necessary to correctly use the class. Document the synchronization assumptions the class makes, if any. If an instance of the class can be accessed by multiple threads, take extra care to document the rules and invariants surrounding multithreaded use.

The class comment is often a good place for a small example code snippet demonstrating a simple and focused usage of the class.

When sufficiently separated (e.g. .h and .cpp files), comments describing the use of the class should go together with its interface definition; comments about the class operation and implementation should accompany the implementation of the class's methods.

## Function Comments

Declaration comments describe use of the function (when it is non-obvious); comments at the definition of a function describe operation.

### Function Declarations

Almost every function declaration should have comments immediately preceding it that describe what the function does and how to use it. These comments may be omitted only if the function is simple and obvious (e.g. simple accessors for obvious properties of the class). These comments should be descriptive ("Opens the file") rather than imperative ("Open the file"); the comment describes the function, it does not tell the function what to do. In general, these comments do not describe how the function performs its task. Instead, that should be left to comments in the function definition.

Types of things to mention in comments at the function declaration:

* What the inputs and outputs are.
* For class member functions: whether the object remembers reference arguments beyond the duration of the method call, and whether it will free them or not.
* If the function allocates memory that the caller must free.
* Whether any of the arguments can be a null pointer.
* If there are any performance implications of how a function is used.
* If the function is re-entrant. What are its synchronization assumptions?

Here is an example:

```
// Returns an iterator for this table.  It is the client's
// responsibility to delete the iterator when it is done with it,
// and it must not use the iterator once the GargantuanTable object
// on which the iterator was created has been deleted.
//
// The iterator is initially positioned at the beginning of the table.
//
// This method is equivalent to:
//    Iterator* iter = table->NewIterator();
//    iter->Seek("");
//    return iter;
// If you are going to immediately seek to another place in the
// returned iterator, it will be faster to use NewIterator()
// and avoid the extra seek.
Iterator* GetIterator() const;
```

However, do not be unnecessarily verbose or state the completely obvious. Notice below that it is not necessary to say "returns false otherwise" because this is implied.

```
// Returns true if the table cannot hold any more entries.
bool IsTableFull();
```

When documenting function overrides, focus on the specifics of the override itself, rather than repeating the comment from the overridden function. In many of these cases, the override needs no additional documentation and thus no comment is required.

When commenting constructors and destructors, remember that the person reading your code knows what constructors and destructors are for, so comments that just say something like "destroys this object" are not useful. Document what constructors do with their arguments (for example, if they take ownership of pointers), and what cleanup the destructor does. If this is trivial, just skip the comment. It is quite common for destructors not to have a header comment.

### Function Definitions

If there is anything tricky about how a function does its job, the function definition should have an explanatory comment. For example, in the definition comment you might describe any coding tricks you use, give an overview of the steps you go through, or explain why you chose to implement the function in the way you did rather than using a viable alternative. For instance, you might mention why it must acquire a lock for the first half of the function but why it is not needed for the second half.

Note you should not just repeat the comments given with the function declaration, in the .h file or wherever. It's okay to recapitulate briefly what the function does, but the focus of the comments should be on how it does it.

## Variable Comments

In general the actual name of the variable should be descriptive enough to give a good idea of what the variable is used for. In certain cases, more comments are required.

### Class Data Members

The purpose of each class data member (also called an instance variable or member variable) must be clear. If there are any invariants (special values, relationships between members, lifetime requirements) not clearly expressed by the type and name, they must be commented. However, if the type and name suffice (int num_events_;), no comment is needed.

In particular, add comments to describe the existence and meaning of sentinel values, such as nullptr or -1, when they are not obvious. For example:

```
private:
 // Used to bounds-check table accesses. -1 means
 // that we don't yet know how many entries the table has.
 int num_total_entries_;
 ```

### Global Variables

All global variables should have a comment describing what they are, what they are used for, and (if unclear) why it needs to be global. For example:

```
// The total number of tests cases that we run through in this regression test.
const int kNumTestCases = 6;
```

## Implementation Comments

In your implementation you should have comments in tricky, non-obvious, interesting, or important parts of your code.

### Explanatory Comments

Tricky or complicated code blocks should have comments before them. Example:

```
// Divide result by two, taking into account that x
// contains the carry from the add.
for (int i = 0; i < result->size(); i++) {
  x = (x << 8) + (*result)[i];
  (*result)[i] = x >> 1;
  x &= 1;
}
```

### Line Comments

Also, lines that are non-obvious should get a comment at the end of the line. These end-of-line comments should be separated from the code by 2 spaces. Example:

```
// If we have enough memory, mmap the data portion too.
mmap_budget = max<int64>(0, mmap_budget - index_->length());
if (mmap_budget >= data_size_ && !MmapData(mmap_chunk_bytes, mlock))
  return;  // Error already logged.
```

Note that there are both comments that describe what the code is doing, and comments that mention that an error has already been logged when the function returns.

If you have several comments on subsequent lines, it can often be more readable to line them up:

```
DoSomething();                  // Comment here so the comments line up.
DoSomethingElseThatIsLonger();  // Two spaces between the code and the comment.
{ // One space before comment when opening a new scope is allowed,
  // thus the comment lines up with the following comments and code.
  DoSomethingElse();  // Two spaces before line comments normally.
}
std::vector<string> list{
                    // Comments in braced lists describe the next element...
                    "First item",
                    // .. and should be aligned appropriately.
                    "Second item"};
DoSomething(); /* For trailing block comments, one space is fine. */
```

### Function Argument Comments

When the meaning of a function argument is nonobvious, consider one of the following remedies:

* If the argument is a literal constant, and the same constant is used in multiple function calls in a way that tacitly assumes they're the same, you should use a named constant to make that constraint explicit, and to guarantee that it holds.
* Consider changing the function signature to replace a bool argument with an enum argument. This will make the argument values self-describing.
* For functions that have several configuration options, consider defining a single class or struct to hold all the options , and pass an instance of that. This approach has several advantages. Options are referenced by name at the call site, which clarifies their meaning. It also reduces function argument count, which makes function calls easier to read and write. As an added benefit, you don't have to change call sites when you add another option.
* Replace large or complex nested expressions with named variables.
* As a last resort, use comments to clarify argument meanings at the call site.

Consider the following example:
 
```
// What are these arguments?
const DecimalNumber product = CalculateProduct(values, 7, false, nullptr);
```

versus:

```
ProductOptions options;
options.set_precision_decimals(7);
options.set_use_cache(ProductOptions::kDontUseCache);
const DecimalNumber product =
    CalculateProduct(values, options, /*completion_callback=*/nullptr);
```

## Don'ts

Do not state the obvious. In particular, don't literally describe what code does, unless the behavior is nonobvious to a reader who understands C++ well. Instead, provide higher level comments that describe why the code does what it does, or make the code self describing.

Compare this:

```
// Find the element in the vector.  <-- Bad: obvious!
auto iter = std::find(v.begin(), v.end(), element);
if (iter != v.end()) {
  Process(element);
}
```

To this:

```
// Process "element" unless it was already processed.
auto iter = std::find(v.begin(), v.end(), element);
if (iter != v.end()) {
  Process(element);
}
```

Self-describing code doesn't need a comment. The comment from the example above would be obvious:

```
if (!IsAlreadyProcessed(element)) {
  Process(element);
}
```

## Punctuation, Spelling and Grammar

Pay attention to punctuation, spelling, and grammar; it is easier to read well-written comments than badly written ones.

Comments should be as readable as narrative text, with proper capitalization and punctuation. In many cases, complete sentences are more readable than sentence fragments. Shorter comments, such as comments at the end of a line of code, can sometimes be less formal, but you should be consistent with your style.

Although it can be frustrating to have a code reviewer point out that you are using a comma when you should be using a semicolon, it is very important that source code maintain a high level of clarity and readability. Proper punctuation, spelling, and grammar help with that goal.

## TODO Comments

Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect.

TODOs should include the string TODO in all caps, followed by the name, e-mail address, bug ID, or other identifier of the person or issue with the best context about the problem referenced by the TODO. The main purpose is to have a consistent TODO that can be searched to find out how to get more details upon request. A TODO is not a commitment that the person referenced will fix the problem. Thus when you create a TODO with a name, it is almost always your name that is given.

```
// TODO(kl@gmail.com): Use a "*" here for concatenation operator.
// TODO(Zeke) change this to use relations.
// TODO(bug 12345): remove the "Last visitors" feature
```

If your TODO is of the form "At a future date do something" make sure that you either include a very specific date ("Fix by November 2005") or a very specific event ("Remove this code when all clients can handle XML responses.").

## Deprecation Comments

Mark deprecated interface points with DEPRECATED comments.

You can mark an interface as deprecated by writing a comment containing the word DEPRECATED in all caps. The comment goes either before the declaration of the interface or on the same line as the declaration.

After the word DEPRECATED, write your name, e-mail address, or other identifier in parentheses.

A deprecation comment must include simple, clear directions for people to fix their callsites. In C++, you can implement a deprecated function as an inline function that calls the new interface point.

Marking an interface point DEPRECATED will not magically cause any callsites to change. If you want people to actually stop using the deprecated facility, you will have to fix the callsites yourself or recruit a crew to help you.

New code should not contain calls to deprecated interface points. Use the new interface point instead. If you cannot understand the directions, find the person who created the deprecation and ask them for help using the new interface point.


# Formatting

Coding style and formatting are pretty arbitrary, but a project is much easier to follow if everyone uses the same style. Individuals may not agree with every aspect of the formatting rules, and some of the rules may take some getting used to, but it is important that all project contributors follow the style rules so that they can all read and understand everyone's code easily.

To help you format code correctly, we've created a [settings file for emacs](https://raw.githubusercontent.com/google/styleguide/gh-pages/google-c-style.el).

## Line Length￼

Each line of text in your code should be at most 80 characters long.

We recognize that this rule is controversial, but so much existing code already adheres to it, and we feel that consistency is important.

**Pros:**

Those who favor this rule argue that it is rude to force them to resize their windows and there is no need for anything longer. Some folks are used to having several code windows side-by-side, and thus don't have room to widen their windows in any case. People set up their work environment assuming a particular maximum window width, and 80 columns has been the traditional standard. Why change it?

**Cons:**

Proponents of change argue that a wider line can make code more readable. The 80-column limit is an hidebound throwback to 1960s mainframes; modern equipment has wide screens that can easily show longer lines.

**Decision:**

80 characters is the maximum.

**Exceptions:*

* Comment lines can be longer than 80 characters if it is not feasible to split them without harming readability, ease of cut and paste or auto-linking -- e.g. if a line contains an example command or a literal URL longer than 80 characters.
 
* A raw-string literal may have content that exceeds 80 characters. Except for test code, such literals should appear near the top of a file.
 
* An #include statement with a long path may exceed 80 columns.
 
* You needn't be concerned about [header guards](#the-define-guard) that exceed the maximum length.

## Non-ASCII Characters￼

Non-ASCII characters should be rare, and must use UTF-8 formatting.

You shouldn't hard-code user-facing text in source, even English, so use of non-ASCII characters should be rare. However, in certain cases it is appropriate to include such words in your code. For example, if your code parses data files from foreign sources, it may be appropriate to hard-code the non-ASCII string(s) used in those data files as delimiters. More commonly, unittest code (which does not need to be localized) might contain non-ASCII strings. In such cases, you should use UTF-8, since that is an encoding understood by most tools able to handle more than just ASCII.

Hex encoding is also OK, and encouraged where it enhances readability — for example, "\xEF\xBB\xBF", or, even more simply, u8"\uFEFF", is the Unicode zero-width no-break space character, which would be invisible if included in the source as straight UTF-8.

Use the u8 prefix to guarantee that a string literal containing \uXXXX escape sequences is encoded as UTF-8. Do not use it for strings containing non-ASCII characters encoded as UTF-8, because that will produce incorrect output if the compiler does not interpret the source file as UTF-8.

You shouldn't use the C++11 char16_t and char32_t character types, since they're for non-UTF-8 text. For similar reasons you also shouldn't use wchar_t (unless you're writing code that interacts with the Windows API, which uses wchar_t extensively).

## Spaces vs. Tabs￼

Use only spaces, and indent 2 spaces at a time.

We use spaces for indentation. Do not use tabs in your code. You should set your editor to emit spaces when you hit the tab key.

## Function Declarations and Definitions￼

Return type on the same line as function name, parameters on the same line if they fit. Wrap parameter lists which do not fit on a single line as you would wrap arguments in a function call.

Functions look like this:

```
ReturnType ClassName::FunctionName(Type par_name1, Type par_name2) {
  DoSomething();
  ...
}
```

If you have too much text to fit on one line:

```
ReturnType ClassName::ReallyLongFunctionName(Type par_name1, Type par_name2,
                                             Type par_name3) {
  DoSomething();
  ...
}
```

or if you cannot fit even the first parameter:

```
ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
    Type par_name1,  // 4 space indent
    Type par_name2,
    Type par_name3) {
  DoSomething();  // 2 space indent
  ...
}
```

Some points to note:

* Choose good parameter names.
* Parameter names may be omitted only if the parameter is unused and its purpose is obvious.
* If you cannot fit the return type and the function name on a single line, break between them.
* If you break after the return type of a function declaration or definition, do not indent.
* The open parenthesis is always on the same line as the function name.
* There is never a space between the function name and the open parenthesis.
* There is never a space between the parentheses and the parameters.
* The open curly brace is always on the end of the last line of the function declaration, not the start of the next line.
* The close curly brace is either on the last line by itself or on the same line as the open curly brace.
* There should be a space between the close parenthesis and the open curly brace.
* All parameters should be aligned if possible.
* Default indentation is 2 spaces.
* Wrapped parameters have a 4 space indent.

Unused parameters that are obvious from context may be omitted:

```
class Foo {
 public:
  Foo(Foo&&);
  Foo(const Foo&);
  Foo& operator=(Foo&&);
  Foo& operator=(const Foo&);
};
```

Unused parameters that might not be obvious should comment out the variable name in the function definition:

```
class Shape {
 public:
  virtual void Rotate(double radians) = 0;
};

class Circle : public Shape {
 public:
  void Rotate(double radians) override;
};

void Circle::Rotate(double /*radians*/) {}
```

```
// Bad - if someone wants to implement later, it's not clear what the
// variable means.
void Circle::Rotate(double) {}
```

Attributes, and macros that expand to attributes, appear at the very beginning of the function declaration or definition, before the return type:

```
MUST_USE_RESULT bool IsOK();
```

## Lambda Expressions￼

Format parameters and bodies as for any other function, and capture lists like other comma-separated lists.

For by-reference captures, do not leave a space between the ampersand (&) and the variable name.

```
int x = 0;
auto x_plus_n = [&x](int n) -> int { return x + n; }
```

Short lambdas may be written inline as function arguments.

```
std::set<int> blacklist = {7, 8, 9};
std::vector<int> digits = {3, 9, 1, 8, 4, 7, 1};
digits.erase(std::remove_if(digits.begin(), digits.end(), [&blacklist](int i) {
               return blacklist.find(i) != blacklist.end();
             }),
             digits.end());
```

## Function Calls￼

Either write the call all on a single line, wrap the arguments at the parenthesis, or start the arguments on a new line indented by four spaces and continue at that 4 space indent. In the absence of other considerations, use the minimum number of lines, including placing multiple arguments on each line where appropriate.

Function calls have the following format:

```
bool result = DoSomething(argument1, argument2, argument3);
```

If the arguments do not all fit on one line, they should be broken up onto multiple lines, with each subsequent line aligned with the first argument. Do not add spaces after the open paren or before the close paren:

```
bool result = DoSomething(averyveryveryverylongargument1,
                          argument2, argument3);
```

Arguments may optionally all be placed on subsequent lines with a four space indent:

```
if (...) {
  ...
  ...
  if (...) {
    bool result = DoSomething(
        argument1, argument2,  // 4 space indent
        argument3, argument4);
    ...
  }
```

Put multiple arguments on a single line to reduce the number of lines necessary for calling a function unless there is a specific readability problem. Some find that formatting with strictly one argument on each line is more readable and simplifies editing of the arguments. However, we prioritize for the reader over the ease of editing arguments, and most readability problems are better addressed with the following techniques.

If having multiple arguments in a single line decreases readability due to the complexity or confusing nature of the expressions that make up some arguments, try creating variables that capture those arguments in a descriptive name:

```
int my_heuristic = scores[x] * y + bases[x];
bool result = DoSomething(my_heuristic, x, y, z);
```

Or put the confusing argument on its own line with an explanatory comment:

```
bool result = DoSomething(scores[x] * y + bases[x],  // Score heuristic.
                          x, y, z);
```

If there is still a case where one argument is significantly more readable on its own line, then put it on its own line. The decision should be specific to the argument which is made more readable rather than a general policy.

Sometimes arguments form a structure that is important for readability. In those cases, feel free to format the arguments according to that structure:

```
// Transform the widget by a 3x3 matrix.
my_widget.Transform(x1, x2, x3,
                    y1, y2, y3,
                    z1, z2, z3);
```

## Braced Initializer List Format￼

Format a [braced initializer](#braced-initializer-list) list exactly like you would format a function call in its place.

If the braced list follows a name (e.g. a type or variable name), format as if the {} were the parentheses of a function call with that name. If there is no name, assume a zero-length name.

```
// Examples of braced init list on a single line.
return {foo, bar};
functioncall({foo, bar});
std::pair<int, int> p{foo, bar};

// When you have to wrap.
SomeFunction(
    {"assume a zero-length name before {"},
    some_other_function_parameter);
SomeType variable{
    some, other, values,
    {"assume a zero-length name before {"},
    SomeOtherType{
        "Very long string requiring the surrounding breaks.",
        some, other values},
    SomeOtherType{"Slightly shorter string",
                  some, other, values}};
SomeType variable{
    "This is too long to fit all in one line"};
MyType m = {  // Here, you could also break before {.
    superlongvariablename1,
    superlongvariablename2,
    {short, interior, list},
    {interiorwrappinglist,
     interiorwrappinglist2}};
```

## Conditionals￼

Prefer no spaces inside parentheses. The if and else keywords belong on separate lines.

There are two acceptable formats for a basic conditional statement. One includes spaces between the parentheses and the condition, and one does not.

The most common form is without spaces. Either is fine, but be consistent. If you are modifying a file, use the format that is already present. If you are writing new code, use the format that the other files in that directory or project use. If in doubt and you have no personal preference, do not add the spaces.

```
if (condition) {  // no spaces inside parentheses
  ...  // 2 space indent.
} else if (...) {  // The else goes on the same line as the closing brace.
  ...
} else {
  ...
}
```

If you prefer you may add spaces inside the parentheses:

```
if ( condition ) {  // spaces inside parentheses - rare
  ...  // 2 space indent.
} else {  // The else goes on the same line as the closing brace.
  ...
}
```

Note that in all cases you must have a space between the if and the open parenthesis. You must also have a space between the close parenthesis and the curly brace, if you're using one.

```
if(condition) {   // Bad - space missing after IF.
if (condition){   // Bad - space missing before {.
if(condition){    // Doubly bad.
```

```
if (condition) {  // Good - proper space after IF and before {.
```

Short conditional statements may be written on one line if this enhances readability. You may use this only when the line is brief and the statement does not use the else clause.

```
if (x == kFoo) return new Foo();
if (x == kBar) return new Bar();
```

This is not allowed when the if statement has an else:

```
// Not allowed - IF statement on one line when there is an ELSE clause
if (x) DoThis();
else DoThat();
```

In general, curly braces are not required for single-line statements, but they are allowed if you like them; conditional or loop statements with complex conditions or statements may be more readable with curly braces. Some projects require that an if must always always have an accompanying brace.

```
if (condition)
  DoSomething();  // 2 space indent.

if (condition) {
  DoSomething();  // 2 space indent.
}
```

However, if one part of an if-else statement uses curly braces, the other part must too:

```
// Not allowed - curly on IF but not ELSE
if (condition) {
  foo;
} else
  bar;

// Not allowed - curly on ELSE but not IF
if (condition)
  foo;
else {
  bar;
}
```

```
// Curly braces around both IF and ELSE required because
// one of the clauses used braces.
if (condition) {
  foo;
} else {
  bar;
}
```

## Loops and Switch Statements￼

Switch statements may use braces for blocks. Annotate non-trivial fall-through between cases. Braces are optional for single-statement loops. Empty loop bodies should use empty braces or continue.

case blocks in switch statements can have curly braces or not, depending on your preference. If you do include curly braces they should be placed as shown below.

If not conditional on an enumerated value, switch statements should always have a default case (in the case of an enumerated value, the compiler will warn you if any values are not handled). If the default case should never execute, simply assert:

```
switch (var) {
  case 0: {  // 2 space indent
    ...      // 4 space indent
    break;
  }
  case 1: {
    ...
    break;
  }
  default: {
    assert(false);
  }
}
```

Braces are optional for single-statement loops.

```
for (int i = 0; i < kSomeNumber; ++i)
  printf("I love you\n");

for (int i = 0; i < kSomeNumber; ++i) {
  printf("I take it back\n");
}
```

Empty loop bodies should use an empty pair of braces or continue, but not a single semicolon.

```
while (condition) {
  // Repeat test until it returns false.
}
for (int i = 0; i < kSomeNumber; ++i) {}  // Good - one newline is also OK.
while (condition) continue;  // Good - continue indicates no logic.
```

```
while (condition);  // Bad - looks like part of do/while loop.
```

## Pointer and Reference Expressions￼

No spaces around period or arrow. Pointer operators do not have trailing spaces.

The following are examples of correctly-formatted pointer and reference expressions:

```
x = *p;
p = &x;
x = r.y;
x = r->y;
```

Note that:

* There are no spaces around the period or arrow when accessing a member.
* Pointer operators have no space after the * or &.

When declaring a pointer variable or argument, you may place the asterisk adjacent to either the type or to the variable name:

```
// These are fine, space preceding.
char *c;
const string &str;

// These are fine, space following.
char* c;
const string& str;
```

It is allowed (if unusual) to declare multiple variables in the same declaration, but it is disallowed if any of those have pointer or reference decorations. Such declarations are easily misread.

```
// Fine if helpful for readability.
int x, y;
```

```
int x, *y;  // Disallowed - no & or * in multiple declaration
char * c;  // Bad - spaces on both sides of *
const string & str;  // Bad - spaces on both sides of &
```

You should do this consistently within a single file, so, when modifying an existing file, use the style in that file.

## Boolean Expressions￼

When you have a boolean expression that is longer than the [standard line length](#line-length), be consistent in how you break up the lines.

In this example, the logical AND operator is always at the end of the lines:

```
if (this_one_thing > this_other_thing &&
    a_third_thing == a_fourth_thing &&
    yet_another && last_one) {
  ...
}
```

Note that when the code wraps in this example, both of the && logical AND operators are at the end of the line. This is more common in Google code, though wrapping all operators at the beginning of the line is also allowed. Feel free to insert extra parentheses judiciously because they can be very helpful in increasing readability when used appropriately. Also note that you should always use the punctuation operators, such as && and ~, rather than the word operators, such as and and compl.

## Return Values￼

Do not needlessly surround the return expression with parentheses.

Use parentheses in return expr; only where you would use them in x = expr;.

```
return result;                  // No parentheses in the simple case.
// Parentheses OK to make a complex expression more readable.
return (some_long_condition &&
        another_condition);
```

```
return (value);                // You wouldn't write var = (value);
return(result);                // return is not a function!
```

## Variable and Array Initialization￼

Your choice of =, (), or {}.

You may choose between =, (), and {}; the following are all correct:

```
int x = 3;
int x(3);
int x{3};
string name = "Some Name";
string name("Some Name");
string name{"Some Name"};
```

Be careful when using a braced initialization list {...} on a type with an std::initializer_list constructor. A nonempty braced-init-list prefers the std::initializer_list constructor whenever possible. Note that empty braces {} are special, and will call a default constructor if available. To force the non-std::initializer_list constructor, use parentheses instead of braces.

```
std::vector<int> v(100, 1);  // A vector of 100 1s.
std::vector<int> v{100, 1};  // A vector of 100, 1.
```

Also, the brace form prevents narrowing of integral types. This can prevent some types of programming errors.

```
int pi(3.14);  // OK -- pi == 3.
int pi{3.14};  // Compile error: narrowing conversion.
```

## Preprocessor Directives￼

The hash mark that starts a preprocessor directive should always be at the beginning of the line.

Even when preprocessor directives are within the body of indented code, the directives should start at the beginning of the line.

```
// Good - directives at beginning of line
  if (lopsided_score) {
##if DISASTER_PENDING      // Correct -- Starts at beginning of line
    DropEverything();
## if NOTIFY               // OK but not required -- Spaces after #
    NotifyClient();
## endif
##endif
    BackToNormal();
  }
```

```
// Bad - indented directives
  if (lopsided_score) {
    #if DISASTER_PENDING  // Wrong!  The "#if" should be at beginning of line
    DropEverything();
    #endif                // Wrong!  Do not indent "#endif"
    BackToNormal();
  }
```

## Class Format￼

Sections in public, protected and private order, each indented one space.

The basic format for a class definition (lacking the comments, see [Class Comments](#class-comments) for a discussion of what comments are needed) is:

```
class MyClass : public OtherClass {
 public:      // Note the 1 space indent!
  MyClass();  // Regular 2 space indent.
  explicit MyClass(int var);
  ~MyClass() {}

  void SomeFunction();
  void SomeFunctionThatDoesNothing() {
  }

  void set_some_var(int var) { some_var_ = var; }
  int some_var() const { return some_var_; }

 private:
  bool SomeInternalFunction();

  int some_var_;
  int some_other_var_;
};
```

Things to note:

* Any base class name should be on the same line as the subclass name, subject to the 80-column limit.
* The public:, protected:, and private: keywords should be indented one space.
* Except for the first instance, these keywords should be preceded by a blank line. This rule is optional in small classes.
* Do not leave a blank line after these keywords.
* The public section should be first, followed by the protected and finally the private section.
* See [Declaration Order](#declaration-order) for rules on ordering declarations within each of these sections.

## Constructor Initializer Lists￼

Constructor initializer lists can be all on one line or with subsequent lines indented four spaces.

The acceptable formats for initializer lists are:

```
// When everything fits on one line:
MyClass::MyClass(int var) : some_var_(var) {
  DoSomething();
}

// If the signature and initializer list are not all on one line,
// you must wrap before the colon and indent 4 spaces:
MyClass::MyClass(int var)
    : some_var_(var), some_other_var_(var + 1) {
  DoSomething();
}

// When the list spans multiple lines, put each member on its own line
// and align them:
MyClass::MyClass(int var)
    : some_var_(var),             // 4 space indent
      some_other_var_(var + 1) {  // lined up
  DoSomething();
}

// As with any other code block, the close curly can be on the same
// line as the open curly, if it fits.
MyClass::MyClass(int var)
    : some_var_(var) {}
```

## Namespace Formatting￼

The contents of namespaces are not indented.

[Namespaces](#namespace) do not add an extra level of indentation. For example, use:

```
namespace {

void foo() {  // Correct.  No extra indentation within namespace.
  ...
}

}  // namespace
```

Do not indent within a namespace:

```
namespace {

  // Wrong.  Indented when it should not be.
  void foo() {
    ...
  }

}  // namespace
```

When declaring nested namespaces, put each namespace on its own line.

```
namespace foo {
namespace bar {
```

## Horizontal Whitespace￼

Use of horizontal whitespace depends on location. Never put trailing whitespace at the end of a line.

### General

```
void f(bool b) {  // Open braces should always have a space before them.
  ...
int i = 0;  // Semicolons usually have no space before them.
// Spaces inside braces for braced-init-list are optional.  If you use them,
// put them on both sides!
int x[] = { 0 };
int x[] = {0};

// Spaces around the colon in inheritance and initializer lists.
class Foo : public Bar {
 public:
  // For inline function implementations, put spaces between the braces
  // and the implementation itself.
  Foo(int b) : Bar(), baz_(b) {}  // No spaces inside empty braces.
  void Reset() { baz_ = 0; }  // Spaces separating braces from implementation.
  ...
```

Adding trailing whitespace can cause extra work for others editing the same file, when they merge, as can removing existing trailing whitespace. So: Don't introduce trailing whitespace. Remove it if you're already changing that line, or do it in a separate clean-up operation (preferably when no-one else is working on the file).

### Loops and Conditionals

```
if (b) {          // Space after the keyword in conditions and loops.
} else {          // Spaces around else.
}
while (test) {}   // There is usually no space inside parentheses.
switch (i) {
for (int i = 0; i < 5; ++i) {
// Loops and conditions may have spaces inside parentheses, but this
// is rare.  Be consistent.
switch ( i ) {
if ( test ) {
for ( int i = 0; i < 5; ++i ) {
// For loops always have a space after the semicolon.  They may have a space
// before the semicolon, but this is rare.
for ( ; i < 5 ; ++i) {
  ...

// Range-based for loops always have a space before and after the colon.
for (auto x : counts) {
  ...
}
switch (i) {
  case 1:         // No space before colon in a switch case.
    ...
  case 2: break;  // Use a space after a colon if there's code after it.
```

### Operators

```
// Assignment operators always have spaces around them.
x = 0;

// Other binary operators usually have spaces around them, but it's
// OK to remove spaces around factors.  Parentheses should have no
// internal padding.
v = w * x + y / z;
v = w*x + y/z;
v = w * (x + z);

// No spaces separating unary operators and their arguments.
x = -5;
++x;
if (x && !y)
  ...
```

### Templates and Casts

```
// No spaces inside the angle brackets (< and >), before
// <, or between >( in a cast
std::vector<string> x;
y = static_cast<char*>(x);

// Spaces between type and pointer are OK, but be consistent.
std::vector<char *> x;
```

## Vertical Whitespace￼

Minimize use of vertical whitespace.

This is more a principle than a rule: don't use blank lines when you don't have to. In particular, don't put more than one or two blank lines between functions, resist starting functions with a blank line, don't end functions with a blank line, and be discriminating with your use of blank lines inside functions.

The basic principle is: The more code that fits on one screen, the easier it is to follow and understand the control flow of the program. Of course, readability can suffer from code being too dense as well as too spread out, so use your judgement. But in general, minimize use of vertical whitespace.

Some rules of thumb to help when blank lines may be useful:

* Blank lines at the beginning or end of a function very rarely help readability.
* Blank lines inside a chain of if-else blocks may well help readability.


# Exception to the Rules

The coding conventions described above are mandatory. However, like all good
rules, these sometimes have exceptions, which we discuss here.

## Existing Non-conformant Code

You may diverge from the rules when dealing with code that does not conform to
this style guide.

If you find yourself modifying code that was written to specifications other
than those presented by this guide, you may have to diverge from these rules in
order to stay consistent with the local conventions in that code. If you are in
doubt about how to do this, ask the original author or the person currently
responsible for the code. Remember that consistency includes local consistency,
too.

## Parting Words

Use common sense and BE CONSISTENT.

If you are editing code, take a few minutes to look at the code around you and
determine its style. If they use spaces around their if clauses, you should,
too. If their comments have little boxes of stars around them, make
your comments have little boxes of stars around them too.

The point of having style guidelines is to have a common vocabulary of coding
so people can concentrate on what you are saying, rather than on how you are
saying it. We present global style rules here so people know the vocabulary.
But local style is also important. If code you add to a file looks drastically
different from the existing code around it, the discontinuity throws readers
out of their rhythm when they go to read it. Try to avoid this.

OK, enough writing about writing code; the code itself is much more
interesting. Have fun!
