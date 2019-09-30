## Contributing to CVC4 #

Contributors to CVC4 are expected to [create their own fork](https://help.github.com/articles/fork-a-repo/) of the CVC4 repository.
All changes that should be merged into master should be submitted and reviewed via [pull requests](https://help.github.com/articles/creating-a-pull-request/). The only exception to that rule are very minor changes (e.g., typos in comments) by developers with write access which may be pushed directly onto master after all Travis builds succeeded.

## Pull Requests ##

1. All changes to be merged should reside on a branch of *your* fork.
    * Travis workers on the main CVC4 repository are shared by everyone and should primarily be used for testing pull requests and `master`. You get separate Travis workers for testing branches on your fork, so it is highly encouraged that you use this for your own and the team's benefit.
    * If you made major changes, break down your changes into small chunks and submit a pull request for each chunk in order to make reviewing less painful.
    * It is recommended to not commit work in progress. You should always create pull requests for self-contained finished chunks. New features that are too big for one pull request should be split into smaller (self-contained) pull requests.
    * If your pull request implements a new feature or major change, it should also update the [NEWS](https://github.com/CVC4/CVC4/blob/master/NEWS) file.
2. Create a pull request via GitHub and select at least one reviewer.
    * one reviewer for minor changes
    * two or more reviewers for everything that is not a minor change
3. You need approval for your pull request from one (minor changes) or two (more than minor changes) reviewers before you can merge your pull request.
4. Commits pushed to the pull request should only contain fixes and changes related to reviewer comments.
    * We require that pull requests are up-to-date with `master` before they can be merged. You can either update your branch on the GitHub page of your pull request or you can (while you are on the branch of your pull request) merge the current `master` using `git pull origin master` (this creates a merge commit that can be squashed when merging the pull request) and then `git push` to update the pull request.
5. Merging pull requests to master. This step can be done on the GitHub page of your pull request.
    * Merging is only possible after Travis has succeeded.
    * Authors of a pull request are expected to perform the merge if they have write access to the repository (reviewers should not merge pull requests of developers that have privileges to do that themselves).
    * Creating merge commits for pull requests is discouraged (we prefer a linear history) and therefore disabled via the GitHub interface.
    * Squash commits are preferred over rebase commits.
        - if the intermediate commits are not of general interest, do a squash commit
    * In most cases, Github should automatically add the pull request number (`#<number>`) to the title of the commit. Do not remove the number and add it if it is missing (useful for debugging/documentation purposes).

## Coding Style Guidelines ##

See details here:
https://github.com/CVC4/CVC4/wiki/Code-Style-Guidelines

## Formatting with clang-format

To set-up the `git clang-format` plugin, follow these steps:
* Download the `git-clang-format` script from [here](https://llvm.org/svn/llvm-project/cfe/trunk/tools/clang-format/git-clang-format)
* Make it executable (`chmod +x git-clang-format`)
* Put it somewhere in your path
* Check that `git clang-format -h` works (notice there's no dash after `git`)

Before committing, you can run:

```
git add --update         # Stage your changes
git clang-format HEAD    # Format the changed lines
```

If you want to format changes from multiple commits, e.g. the last ten commits,
do:

```
git clang-format HEAD~10 # Format the changes in the last ten commits
```

For (neo)vim there is the
[vim-clang-format](https://github.com/rhysd/vim-clang-format) plugin for
formatting files and blocks of code. 
For emacs there is the analogous 
[clang-format.el](https://github.com/sonatard/clang-format).

Clang-format uses a configuration file that describes the formatting style.
Make sure that you use the `.clang-format` file in the CVC4 repository (this
should happen automatically with `git clang-format`).

### Checking the Code Coverage of Unit/System/Regression Tests ###
If you want to check how many lines of code are covered by your unit tests you
can configure and build CVC4 with

```
./configure.sh debug --coverage
cd build
make coverage -j16 ARGS="-R <REGEX>"
```

`<REGEX>` is a regular expression that matches one or more unit/system/regression tests. You will find the coverage report in `build/coverage`.

Nightly coverage reports are available [on our website](http://cvc4.cs.stanford.edu/downloads/builds/coverage/).

## Communicating with the User

All output should go through Debug, Warning, Notice, Chat, and Trace.

Examples:
```
#include "util/output.h"
CVC4::Debug("arith") << "foo!";                                                      // prints "foo!" if arith debugging is on
CVC4::Warning() << "Equivalence classes didn't get merged.";                         // prints unless user gave -q or in SMT-COMP mode
CVC4::Notice() << "Hi, so you don't get bored, here are some statistics: " << stats; // if user gives -v
CVC4::Chat() << "I feel like doing some theory propagation.";                        // if user gives -vv
CVC4::Trace("arith") << "<ralph>I'm now calling a function!</ralph>";                // if user gives -vvv
```

For non-debug/tracing builds, CVC4::Debug/Trace are a no-op respectively and
everything will be inlined away.

## Assertions

TODO: Update after new assertions have been implemented.

## Testing

In this section, we explain the three different types of tests we do in CVC4: regression tests, unit tests and system tests. Information on how to run the different types of tests can be found in the [INSTALL](https://github.com/CVC4/CVC4/blob/master/INSTALL.md#testing-cvc4) guide.

### Regression Tests

Regression tests consist of input files and expected outcomes, so they perform end-to-end testing of the CVC4 binary. All the regression tests are located in `test/regression/`. See the [README](https://github.com/CVC4/CVC4/blob/master/test/regress/README.md) in the corresponding directory for details on the format, the organization, and how to add new regressions.

### Unit Tests

Unit tests a small portion (a unit) of the code base. We use [CxxTest](https://cxxtest.com/) to implement the unit tests. To run the unit tests, CxxTest needs to be installed on the machine.

All the unit tests are located in `test/unit/`. There are two unit tests for modules:

- those written by the main author of the module/piece of functionality (white-box)
- those written by another group member to test the exported interface of the module (black-box)

TODO: Explain details

### System Tests

System, or API, testing is a form of regression testing on CVC4 libraries rather than the driver. Rather than `.cvc` and `.smt2` instances as input, a system test is a source file that is built and linked against the cvc4 libraries and uses its API, bypassing the usual CVC4 driver. These tests are located under `test/system/`. 

## Coverage Testing

Every non-exceptional line of code should be covered by our tests. To generate code coverage information using [gcov](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html), configure CVC4 with `--coverage`, compile the project, then run `make coverage`. This generates an HTML report of the coverage information in `<build_dir>/coverage`.

## Source Code Tree

* [`cmake`](https://github.com/CVC4/CVC4/tree/master/cmake)
  CMake configurations and finder modules for building CVC4.
* [`contrib`](https://github.com/CVC4/CVC4/tree/master/contrib)
  Maintainer scripts and other things that aren't directly part of CVC4.
* [`doc`](https://github.com/CVC4/CVC4/tree/master/doc)
  Files to generate API documentation and man pages.
* [`examples`](https://github.com/CVC4/CVC4/tree/master/examples)
  Examples on how to use CVC4's API in different languages.
* [`licenses`](https://github.com/CVC4/CVC4/tree/master/licenses)
  Additional licenses of CVC4's dependencies.
* [`proofs/signatures`](https://github.com/CVC4/CVC4/tree/master/)
  CVC4's LFSC signatures.
* [`src`](https://github.com/CVC4/CVC4/tree/master/src)
  + [`api`](https://github.com/CVC4/CVC4/tree/master/src/api)
    Public API.
  + [`base`](https://github.com/CVC4/CVC4/tree/master/src/base)
    Assertion/check macros and other base utilities.
  + [`bindings`](https://github.com/CVC4/CVC4/tree/master/src/bindings)
    Language bindings.
  + [`context`](https://github.com/CVC4/CVC4/tree/master/src/context)
    Context-dependent data structures.
  + [`decision`](https://github.com/CVC4/CVC4/tree/master/src/decision)
    Decision engine and decision strategies.
  + [`expr`](https://github.com/CVC4/CVC4/tree/master/src/expr)
    Expression and node manager module.
  + [`include`](https://github.com/CVC4/CVC4/tree/master/src/include)
    Systemwide includes.
  + [`lib`](https://github.com/CVC4/CVC4/tree/master/src/lib)
    Replacement functions for some library functions not available on all platforms.
  + [`main`](https://github.com/CVC4/CVC4/tree/master/src/main)
    Source for the main CVC4 binary.
  + [`options`](https://github.com/CVC4/CVC4/tree/master/src/options)
    Options module.
  + [`parser`](https://github.com/CVC4/CVC4/tree/master/src/parser)
    Parsers for supported CVC4 input formats.
  + [`preprocessing`](https://github.com/CVC4/CVC4/tree/master/src/preprocessing)
    Preprocessing passes.
  + [`printer`](https://github.com/CVC4/CVC4/tree/master/src/printer)
    Printers for supported CVC4 output formats.
  + [`proof`](https://github.com/CVC4/CVC4/tree/master/src/proof)
    Proof manager and related data structures.
  + [`prop`](https://github.com/CVC4/CVC4/tree/master/src/prop)
    Propositional engine and SAT solvers.
  + [`smt`](https://github.com/CVC4/CVC4/tree/master/src/smt)
    SMT engine, model, and commands.
  + [`smt_util`](https://github.com/CVC4/CVC4/tree/master/src/smt_util)
    SMT specific utility classes.
  + [`theory`](https://github.com/CVC4/CVC4/tree/master/src/theory)
    Theory engine and all theory solvers.
  + [`util`](https://github.com/CVC4/CVC4/tree/master/src/util)
    Utility classes.
* [`test`](https://github.com/CVC4/CVC4/tree/master/test)
  Unit/system/regression tests.
