This document describes how you can add a new quantifiers module to cvc5.

_Note._ Paths mentioned in this document are relative to the cvc5/src directory.

**Step 1.**
Clone the repository and switch to a new branch.

```bash
$ git clone https://github.com/cvc5/cvc5.git my-cvc5
$ cd my-cvc5
$ git branch my-quantifiers-module
$ git switch my-quantifiers-module
```

**Step 2.**
Write a header file for your module, theory/quantifiers/my_quantifiers_module.h

```c++
#include "cvc5_private.h"

#ifndef CVC5__THEORY__QUANTIFIERS__MY_QUANTIFIERS_MODULE_H
#define CVC5__THEORY__QUANTIFIERS__MY_QUANTIFIERS_MODULE_H

#include "smt/env_obj.h"
#include "theory/quantifiers/quant_module.h"

namespace cvc5::internal {
namespace theory {
namespace quantifiers {

class MyQuantifiersModule : public QuantifiersModule 
{
 public:
  MyQuantifiersModule(Env& env, QuantifiersState& qs,
    QuantifiersInferenceManager& qim, QuantifiersRegistry& qr,
    TermRegistry& tr);

  ~MyQuantifiersModule();

  bool needsCheck(Theory::Effort e) override;

  void reset_round(Theory::Effort e) override;

  void check(Theory::Effort e, QEffort quant_e) override;

  std::string identify() const override;
};

} // namespace quantifiers
} // namespace theory
} // namespace cvc5::internal

#endif /* CVC5__THEORY__QUANTIFIERS__MY_QUANTIFIERS_MODULE_H */
```

**Step 3.**
Implement the methods declared above in theory/quantifiers/my_quantifiers_module.cpp

```c++
#include "theory/quantifiers/my_quantifiers_module.h"

namespace cvc5::internal {
namespace theory {
namespace quantifiers {

MyQuantifiersModule::MyQuantifiersModule(Env& env, QuantifiersState& qs,
  QuantifiersInferenceManager& qim, QuantifiersRegistry& qr,
  TermRegistry& tr)
  : QuantifiersModule(env, qs, qim, qr, tr) 
{
}

MyQuantifiersModule::~MyQuantifiersModule() 
{
}

bool MyQuantifiersModule::needsCheck(Theory::Effort e) 
{
  return true;
}

void MyQuantifiersModule::reset_round(Theory::Effort e) 
{
}

void MyQuantifiersModule::check(Theory::Effort e, QEffort quant_e) 
{
  std::cout << "Hello, World!" << std::endl;
}

std::string MyQuantifiersModule::identify() const
{
  return "my-quantifiers-module";
}

} // namespace quantifiers
} // namespace theory
} // namespace cvc5::internal
```

**Step 4.**
Add the files you just created to the list of source files in CMakeLists.txt

```cmake
libcvc5_add_sources(
  # ... existing lines ...
  theory/quantifiers/mbqi_fast_sygus.h
  # vvv new lines vvv
  theory/quantifiers/my_quantifiers_module.cpp
  theory/quantifiers/my_quantifiers_module.h
  # ^^^ new lines ^^^
  theory/quantifiers/oracle_checker.cpp
  # ... existing lines ...
)
```

**Step 5.**
Add an instance of your module to the vector of quantifiers modules.

Make two small changes to theory/quantifiers/quantifiers_modules.h (1) include the module's header file, and (2) add a smart pointer to an instance of the module as a field.

```c++
// ... existing include directives ...
#include "theory/quantifiers/mbqi_fast_sygus.h"
// vvv new line vvv
#include "theory/quantifiers/my_quantifiers_module.h"
// ^^^ new line ^^^
#include "theory/quantifiers/oracle_engine.h"
// ... existing include directives ...

// ...

class QuantifiersModules
{
 // ...

 private:
  // ... existing field declarations ...
  /** model-based quantifier instantiation */
  std::unique_ptr<InstStrategyMbqi> d_mbqi;
  // vvv new lines vvv
  /** my quantifiers module */
  std::unique_ptr<MyQuantifiersModule> d_my_quantifiers_module;
  // ^^^ new lines ^^^
  /** Oracle engine */
  std::unique_ptr<OracleEngine> d_oracleEngine;
  // ... existing field declarations ...
};
```

Then make the following change to theory/quantifiers/quantifiers_modules.cpp.
The quantifiers option myQuantifiersModule referenced below will be defined in step 6.

```c++
void QuantifiersModules::initialize(/* existing formal parameters */)
{
  // ... existing module creation statements ...
  if (options.quantifiers.mbqi) 
  { 
    // ...
  }
  // vvv new lines vvv
  if (options.quantifiers.myQuantifiersModule) 
  {
    d_my_quantifiers_module.reset(
      new MyQuantifiersModule(env, qs, qim, qr, tr));
    modules.push_back(d_my_quantifiers_module.get());
  }
  // ^^^ new lines ^^^
  if (options.quantifiers.oracles) 
  { 
    // ...
  }
  // ... existing module creation statements ...
}
```

**Step 6.**
Disable your module by default, and add a command-line option to cvc5 that enables it.
This can be done by adding a new entry to options/quantifiers_options.toml

```toml
### My quantifiers module options

[[option]]
  name     = "myQuantifiersModule"
  category = "expert"
  long     = "my-quantifiers-module"
  type     = "bool"
  default  = "false"
  help     = "a dummy quantifiers module that prints Hello, World! to standard output on each run"
```

**Step 7.**
Commit your changes, run a debug build of cvc5, and modify your environment variables as described in step 8 of the [tutorial on adding a new command to cvc5](https://github.com/cvc5/cvc5/wiki/Adding-a-new-command-to-cvc5).

Ensure that your quantifiers module is triggered only when enabled, and only on problems that involve quantifier instantiation.  

Consider the following files.

```
;; no-quant-inst.smt2
(set-logic UF)
(declare-sort S 0)
(declare-const a S)
(declare-fun f (S) S)
(assert (not (= (f a) a)))
(assert (= (f (f a)) a))
(assert (= (f (f (f a))) a))
(check-sat)
```

```
;; quant-inst.smt2
(set-logic UF)
(declare-sort S 0)
(declare-const a S)
(declare-fun f (S) S)
(assert (forall ((x S)) (= (f (f x)) x)))
(assert (not (= a (f (f (f (f a)))))))
(check-sat)
```

Run `my-cvc5` on both files with the command-line flag `--my-quantifiers-module`.

The command `my-cvc5 --my-quantifiers-module no-quant-inst.smt2` should print just `unsat`.

On the other hand `my-cvc5 --my-quantifiers-module quant-inst.smt2` should print `Hello, World!` a few times followed by `unsat`.