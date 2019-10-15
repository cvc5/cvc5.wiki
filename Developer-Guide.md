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

Use assertions for pre- and postconditions, invariants and any other assumption you require to hold true for a given piece of code. Use plenty, but in a meaningful way.

Assertions are by default enabled in `debug` builds. You can additionally turn them on with `--assertions` and off with `--no-assertions` at configure time.

CVC4 provides the following special macros for assertions:

- **Assert**  
Use as you would use `assert` from `<cassert>`.
A `CVC4::AssertionException` is thrown if it fails. When assertions are turned off, this is a no-op and everything is optimized away.
```
 #include "util/assert.h"
 CVC4::Assert(condition); // asserts condition is true
 CVC4::Assert(condition, "error message on fail"); // asserts condition is true, custom error message
```

- **Unreachable**  
Use to indicate that code is intended to be unreachable.
This macro is always checked, even when assertions are disabled.
It will throw a `CVC4::UnreachableCodeException` (a subclass of `CVC4::AssertionException`):
```
 #include "util/assert.h"
 CVC4::Unreachable(); // flags (supposedly) unreachable code; fails even under --no-assertions
 CVC4::Unreachable("error message"); // custom error message
```

- **AlwaysAssert**  
Use for strong assertions that will *always* be checked, even when assertions are disabled.
Use very sparingly, and only if the performance overhead is negligible.
It will throw a `CVC4::AssertionException` (same as `Assert()`).
```
 #include "util/assert.h"
 CVC4::AlwaysAssert(condition);
 CVC4::AlwaysAssert(condition, "error message");
```

- **Unhandled**  
Use to indicate that a particular case is unhandled, e.g., in a switch statement that was designed to handle all cases.
This macro is always checked, even when assertions are disabled.
Ideally, we don't want any occurrences of this macro. If used, then only in combination with a corresponding issue that addresses this unhandled case.
It will throw a `CVC4::UnhandledCaseException` (a subclass of `CVC4::UnreachableCodeException`):
```
 #include "util/assert.h"
 CVC4::Unhandled(); // flags an unhandled case; fails even under --disable-assertions
 CVC4::Unhandled(the_case); // same but prints out the_case that's unhandled as well (which should be whatever is in the switch)
 CVC4::Unhandled("error message"); // custom error message
 CVC4::Unhandled(the_case, "error message"); // custom error message with the_case that is unhandled
```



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

## CVC4 Build System

CVC4's build system uses [CMake](https://cmake.org) and provides the following
pre-defined build profiles:

- [competition](https://github.com/CVC4/CVC4/blob/master/cmake/ConfigCompetition.cmake)
	Maximally optimized, assertions and tracing disabled, muzzled.
- [debug](https://github.com/CVC4/CVC4/blob/master/cmake/ConfigDebug.cmake)
	Unoptimized, debug symbols, assertions, and tracing enabled.
- [production](https://github.com/CVC4/CVC4/blob/master/cmake/ConfigProduction.cmake) (**default**)
	Optimized, assertions and tracing disabled.
- [testing](https://github.com/CVC4/CVC4/blob/master/cmake/ConfigTesting.cmake)
	Optimized debug build.

The default build profile is **production**, which you will get if you just
run `./configure.sh`. To choose a different build profile use:

```
./configure.sh <profile>
```

You can customize a build with the options provided via `./configure.sh -h`.
For example,
to compile a debug build with profiling support enabled use:

```
./configure.sh debug --profiling
```

### Working with Multiple Build Profiles

You can configure multiple CVC4 builds to be built in separate build
directories. By default `./configure.sh` creates a directory `build`,
with `./configure.sh --name=<build-directory>` you can create a build directory
with name `<build-directory>`.

### Determining the Build Type from a Binary

You can determine the build type of a CVC4 binary with the `--show-config`
command-line option.
For example, the following command shows the config of a production build.

```
$ build/bin/cvc4 --show-config
This is CVC4 version 1.8-prerelease [git master 923abd70]
compiled with GCC version 9.1.0
on Sep 30 2019 13:48:47

Copyright (c) 2009-2019 by the authors and their institutional
affiliations listed at http://cvc4.cs.stanford.edu/authors

CVC4 is open-source and is covered by the BSD license (modified).

THIS SOFTWARE IS PROVIDED AS-IS, WITHOUT ANY WARRANTIES.
USE AT YOUR OWN RISK.

CVC4 incorporates code from ANTLR3 (http://www.antlr.org).
See licenses/antlr3-LICENSE for copyright and licensing information.

This version of CVC4 is linked against the following third party
libraries covered by the LGPLv3 license.
See licenses/lgpl-3.0.txt for more information.

  GMP - Gnu Multi Precision Arithmetic Library
  See http://gmplib.org for copyright information.

See the file COPYING (distributed with the source code, and with
all binaries) for the full CVC4 copyright, licensing, and (lack of)
warranty information.

version       : 1.8-prerelease
scm           : git [master 923abd70]

library       : 1.8.0

debug code    : no
statistics    : yes
replay        : no
tracing       : no
dumping       : yes
muzzled       : no
assertions    : no
proof         : yes
coverage      : no
profiling     : no
asan          : no
competition   : no

abc           : no
cln           : no
glpk          : no
cadical       : no
cryptominisat : no
drat2er       : no
gmp           : yes
lfsc          : no
readline      : no
symfpu        : no

```

#### Shared vs. Statically Linked Binaries

To see if the binary is statically linked, or not, use the `ldd` command:

```
$ ldd bin/cvc4 
        linux-vdso.so.1 (0x00007ffc878b9000)
        libcvc4parser.so.6 => /home/cvc4/build/src/parser/libcvc4parser.so.6 (0x00007ff924e4c000)
        libcvc4.so.6 => /home/cvc4/build/src/libcvc4.so.6 (0x00007ff923b1b000)
        libgmp.so.10 => /usr/lib/libgmp.so.10 (0x00007ff923a5e000)
        libstdc++.so.6 => /usr/lib/libstdc++.so.6 (0x00007ff923876000)
        libm.so.6 => /usr/lib/libm.so.6 (0x00007ff923730000)
        libgcc_s.so.1 => /usr/lib/libgcc_s.so.1 (0x00007ff923716000)
        libc.so.6 => /usr/lib/libc.so.6 (0x00007ff923551000)
        /lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007ff925119000)
```

The above output is from a dynamically linked CVC4 binary, which is dynamically
linked against the CVC4 libraries `libcvc4parser.so.6` and `libcvc4.so.6`.
This is the default behavior of the build system.

If the CVC4 libraries are missing from the list, the binary was statically
linked against the CVC4 libraries and dynamically linked against system
libraries.
This can be achieved by configuring with
`./configure.sh --static --no-static-binary`.

```
$ ldd bin/cvc4 
        linux-vdso.so.1 (0x00007ffc61043000)
        libgmp.so.10 => /usr/lib/libgmp.so.10 (0x00007fe252538000)
        libstdc++.so.6 => /usr/lib/libstdc++.so.6 (0x00007fe252350000)
        libm.so.6 => /usr/lib/libm.so.6 (0x00007fe25220a000)
        libgcc_s.so.1 => /usr/lib/libgcc_s.so.1 (0x00007fe2521f0000)
        libc.so.6 => /usr/lib/libc.so.6 (0x00007fe25202d000)
        /lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007fe253ae2000)
```

If you want a fully static binary, which is also statically link against system
libraries use: `./configure.sh --static`.

```
$ ldd bin/cvc4 
        not a dynamic executable

```

Note that on some platforms compiling a fully static binary may be difficult
or not possible. In these cases use the `--no-static-binary` configure option.

## Creating releases

1. Update copyright headers

    Run
	```contrib/update-copyright.pl``` 
	which will update directories `src/`, `examples/` and `test/` 
    
2. Update files which refer to the version

    * Update copyright year in [Configuration::copyright()](https://github.com/CVC4/CVC4/blob/master/src/base/configuration.cpp)
    * Update "CVC4 prerelease version 1.x" to "CVC4 release version 1.x" in
      [INSTALL.md](https://github.com/CVC4/CVC4/blob/master/INSTALL.md)
      
      Note that after release it must be updated again to "CVC4 prerelease version
      1.(x+1)"
      
    * Update [NEWS](https://github.com/CVC4/CVC4/blob/master/NEWS)
    
3. Update file library version 

    * Increment by 1 the value of `CVC4_SOVERSION` in
      [CMakeLists.txt](https://github.com/CVC4/CVC4/blob/master/CMakeLists.txt). For
      version 1.7 its value is 6.
    
    * Erase `CVC4_EXTRAVERSION` ("-prerelease" -> "") in that file. 
    
      After the release that should be reverted and the `CVC4_MINOR` number should be
      bumped.
      
4. Publish sources and binary on the webpage

     Note that the commands below should run on barrett1, which has all required
     libraries are installed.
  
    * Run nightly script to create release binaries
    
      ```./nightly.sh -b "win64-opt x86_64-linux-static-opt" -j 8 -e no -f -r 0 dest pub```
    
      Flags such that it generates no email, only windows and linux build, only
      regress 0. 
      
      - Note that you must use `-r 0` *only if* nightlies passed and TRIVIAL changes
      were made.
    
      - Also note that the nightly script will only work if you are authorized to
        use docker (necessary for the windows build).
    
    * Go to [https://github.com/CVC4/CVC4/releases](https://github.com/CVC4/CVC4/releases), create release tag.
      - win64 and x86_64-linux binaries should be added as assets for the release
      - Add "changes since" from [NEWS](https://github.com/CVC4/CVC4/blob/master/NEWS) to the description of the release
    
    * Copy x86_64-linux binary to
      `/afs/cs.stanford.edu/u/barrett/www-cvc4/downloads/builds/x86_64-linux-opt/cvc4-<version>-x86_64-linux-opt`
    
    * Copy win64 binary to
      `/afs/cs.stanford.edu/u/barrett/www-cvc4/downloads/builds/win/cvc4-<version>-x86_64-linux-opt`
    
    * Make links in Download webpage to point to github tarball of release
    
    