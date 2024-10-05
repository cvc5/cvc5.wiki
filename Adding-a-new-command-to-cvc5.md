As you familiarize yourself with cvc5's various internal APIs, you may want to define a new command that can run your choice of C++ code.

This wiki page contains instructions on how you can add a "Hello, World!" command to the solver. 

If everything goes well, you should be able to run your command like so.

```bash
$ echo '(set-logic ALL) (hello-world)' | my-cvc5 -
Hello, World!
```

**Step 1.** Clone the repository and switch to a new branch.

```bash
$ git clone https://github.com/cvc5/cvc5.git my-cvc5
$ cd my-cvc5
$ git branch hello-world
$ git checkout hello-world
```

_Note._ Henceforth all paths will be relative to my-cvc5/src

**Step 2.** Add a parser token for the new command.

Modify parser/tokens.h

```c++
enum Token : uint32_t
{
  EOF_TOK = 0,
  ALPHA,
  /* ... */
  UNTERMINATED_STRING_LITERAL,
  HELLO_WORLD_TOK, /* <= new */
  NONE
};
```

**Step 3.** Add a class for the new command. 

i. Add the following class definition to parser/commands.h

```c++
class CVC5_EXPORT HelloWorldCommand : public Cmd
{
 public:
  HelloWorldCommand() {}
  void invoke(cvc5::Solver* solver, parser::SymManager* sm) override;
  std::string getCommandName() const override;
  void toStream(std::ostream& out) const override;
};
```

ii. Implement the declared functions in parser/commands.cpp

```c++
void HelloWorldCommand::invoke(cvc5::Solver* solver, SymManager* sm) {
  /* we'll define hello_world() in step 6 */
  solver->hello_world(); 
}

std::string HelloWorldCommand::getCommandName() const {
  return "hello-world";
}

void HelloWorldCommand::toStream(std::ostream& out) const {
  /* we'll implement toStreamCmdHelloWorld in step 4 */
  internal::Printer::getPrinter(out)->toStreamCmdHelloWorld(out);
}
```

**Step 4.** Declare and implement printers for the new command.

`getPrinter()` as invoked by `toStream()` in step 3 returns an instance of `Printer` whose subclasses are `AstPrinter` and `Smt2Printer`.  We must declare and implement `toStreamCmdHelloWorld` in all three classes.

i. Add this declaration to printer/printer.h

```c++
class CVC5_EXPORT Printer
{
  public:
    /* ... */
    virtual void toStreamCmdHelloWorld(std::ostream& out) const; /* <= new */

  /* ... */
}
```

ii. Add its implementation to printer/printer.cpp

```c++
void Printer::toStreamCmdHelloWorld(std::ostream& out) const {
  printUnknownCommand(out, "quit");
}
```

iii. Add this public declaration to both printer/ast/ast_printer.h and printer/smt2/smt2_printer.h

```c++
void toStreamCmdHelloWorld(std::ostream& out) const override;
```

iv. Add this implementation to printer/ast/ast_printer.cpp

```c++
void AstPrinter::toStreamCmdHelloWorld(std::ostream& out) const {
  out << "HelloWorld()" << std::endl;
}
```

and add this one to printer/smt2/smt2_printer.cpp 

```c++
void Smt2Printer::toStreamCmdHelloWorld(std::ostream& out) const {
  out << "(hello-world)";
}
```

**Step 5.** Modify the parser to handle the new command.

Make two changes in parser/smt2/smt2_cmd_parser.cpp

i. Update the `Smt2CmdParser` constructor

```c++
Smt2CmdParser::Smt2CmdParser(/* ... */) {
  /* ... */
  if (!d_lex.isStrict()) {
    /* ... */
    d_table["hello-world"] = Token::HELLO_WORLD_TOK; /* <= new */
  }
  /* ... */
}
```

ii. Add a new case to the `parseNextCommand()` function

```c++
std::unique_ptr<Cmd> Smt2CmdParser::parseNextCommand()
{
  /* ... */
  switch (tok)
  {
    /* ... */
    /* vvv new vvv */
    case Token::HELLO_WORLD_TOK: 
    {
      Trace("parser") << "read (hello-world)" << std::endl;
      cmd.reset(new HelloWorldCommand());
    }
    break;
    /* ^^^ new ^^^ */
    /* ... */
  }
  /* ... */
}
```

**Step 6.** Add the external API function for the new command.

i. Declare the function in ../include/cvc5/cvc5.h

```c++
class CVC5_EXPORT Solver {
  public:
    /* ... */
    void hello_world() const; /* <= new */
  /* ... */
}
```

ii. Implement it within the cvc5 namespace in api/cpp/cvc5.cpp

```c++
namespace cvc5 {
  /* ... */
  void Solver::hello_world() const { d_slv->hello_world(); } /* <= new */
}
```

**Step 7.** Add the internal API function for the new command.

i. Declare the function in smt/solver_engine.h

```c++
class CVC5_EXPORT SolverEngine {
  public: 
    /* ... */
    void hello_world(); /* <= new */
}
```

ii. Implement it in smt/solver_engine.cpp

```c++
void SolverEngine::hello_world() {
  finishInit();
  Assert(d_state->isFullyInited());
  std::cout << "Hello, World!" << std::endl;
}
```

**Step 8.** Configure and run a debug build of cvc5.

Run the following from the my-cvc5 folder, changing the installation prefix to suit your preference.

```bash
$ ./configure.sh debug --prefix="$HOME/local/my-cvc5" --program-prefix='my-' --auto-download
$ cd build
$ make
$ make install
$ export LD_LIBRARY_PATH="$HOME/local/my-cvc5/lib64:$LD_LIBRARY_PATH"
$ export PATH="$HOME/local/my-cvc5/bin:$PATH"
$ echo '(set-logic ALL) (hello-world)' | my-cvc5 -
Hello, World!
```