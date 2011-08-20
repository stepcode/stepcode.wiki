Roadmap for SCL


* v0.1:  Get familiar with the technology, improve code portability and quality, and bring new people to the project.
 - update SCL to latest compilers
     -  **done** on linux, osx, mingw (mingw - pull request #46 needs double-checked and merged)
     -  MSVC will have to wait - will probably require extensive changes
 - fix compiler/flex/bison warnings
     -  only **one left** - issue #48
 - port to Win/Lin/OSX
     -  linux, osx: **done**
     -  windows: works with mingw
 - tests
     -  **done**: cmake can run `fedex_plus` on a schema and compile the resulting source code
     -  it also builds a `p21read_schema-name` executable which reads, parses, and writes a p21 file
* v0.2: 
 - finish cleaning up code
 - fix problems with ap203e2 schema, perhaps others
 - create tool to aid in debugging of schema problems
 - port to MSVC?
