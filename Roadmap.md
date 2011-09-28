Roadmap for SCL


* v0.1:  Get familiar with the technology, improve code portability and quality, and bring new people to the project.
 - update SCL to latest compilers
     -  **done** on linux, osx, mingw 
     -  MSVC will have to wait - huge number of warnings and errors. BRL-CAD will *probably* take care of this once they have the lemon parser working.
 - fix compiler/flex/bison warnings
     -  **done**
 - port to Win/Lin/OSX
     -  linux, osx: **done**
     -  windows: works with mingw
 - tests
     -  **done**: cmake can run `fedex_plus` on a schema and compile the resulting source code
     -  it also builds a `p21read_schema-name` executable which reads, parses, and writes a p21 file
* v0.2: target Sept. 28?
 - **some done** - clean up code
 - **done** - fix problems with ap203e2 schema
 - demonstrate p21read on ap214ed3 and ap203ed2 for CAX-IF
* v0.3: target Oct. 19
 - port to windows
      - generate flex/bison sources and work other MSVC issues
      - start re2c/lemon parser 
 - test on ap242 CD?
 - fix problems with other schemas
 - more cleanup - finish it, hopefully!
 - create tool to aid in debugging of schema problems?
* v0.4: 
 - start generation for python