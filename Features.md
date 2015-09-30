* :+1: Create project / import existing sources: works
* :+1: Syntax highlighting: works (except in string templates and popups like completion/documentation)
* :+1: Parser: works
* :hand: Type checker: works partially (1)
* :+1: Comment code: works
* :+1: Code folding: works
* :+1: Brace matching: works
* :hand: Build project: works on simple cases (no dependencies between IntelliJ modules, etc.)
* :hand: Run/Debug configuration: work, you can run a toplevel function, you can set breakpoints and watch variables
* :hand: Go to declaration: works partially 
  - opens the correct file, but doesn't highlight the correct declaration
  - does not work for multiple implementations (e.g. classes satisfying an interface)
* :hand: Code completion: mostly done (1)
* :x: Structure window: should work but there seems to be a bug
* :+1: Code formatting/indentation: mostly works (does not use ceylon.formatter)
* :hand: Live templates + postfix completion: POC for one of each
* :x: Index of declarations for fast navigation
* :hand: Go to class/symbol (needs index)
* :x: Mixed Java/Ceylon projects
* :hand: Quick fixes (WIP)
* :x: Refactorings
* Many other things that I missed :)

(1) Since the model is not fully loaded, the type checker is not aware of every type it should know. As a result, errors are shown which shouldn't be there, and some features don't work entirely.