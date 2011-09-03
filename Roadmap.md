Roadmap for SCL


* v0.1:  Get familiar with the technology, improve code portability and quality, and bring new people to the project.
 - update SCL to latest compilers
     -  **done** on linux, osx, mingw (mingw - pull request [#46](https://github.com/mpictor/StepClassLibrary/pull/46) needs reviewed and merged)
     -  MSVC will have to wait - huge number of warnings and errors. BRL-CAD will *probably* take care of this once they have the lemon parser working.
 - fix compiler/flex/bison warnings
     -  pull request [#49](https://github.com/mpictor/StepClassLibrary/pull/49) fixes all but one of the remaining warnings
     -  issue [#48](https://github.com/mpictor/StepClassLibrary/issues/48) is the last warning (**done**)
 - port to Win/Lin/OSX
     -  linux, osx: **done**
     -  windows: works with mingw
 - tests
     -  **done**: cmake can run `fedex_plus` on a schema and compile the resulting source code
     -  it also builds a `p21read_schema-name` executable which reads, parses, and writes a p21 file
* v0.2: target Sept. 28?
 - finish cleaning up code
 - fix problems with ap203e2 schema, perhaps others
 - create tool to aid in debugging of schema problems
 - demonstrate p21read on ap214ed3 and ap203ed2 for CAX-IF
 - port to windows
      - try lemon parser
* v0.3: target Oct. 19
 - port to MSVC?
 - test on ap242 CD?
