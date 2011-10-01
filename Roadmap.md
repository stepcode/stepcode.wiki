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
 - fix part 21 read/write issues, esp. wrt ap203e2
 - investigate fedex_plus warnings on ap203e2, ap214e3
 - need tests to verify that changes do not break anything
      - integrate express engine, step toybox tools into test regimen
 - port to windows
      - generate flex/bison sources and work other MSVC issues (BRL-CAD)
      - start re2c/lemon parser (BRL-CAD)
 - test on ap242 CD?
      - the errors on ap242 and ap210 are **identical**. ap209 has similar errors.
      - if we get ap242 working, the current errors in ap210 and ap209 will probably go away.
 - fix problems with other schemas
 - more cleanup if there is time
 - create tool to aid in debugging of schema problems?
* v0.4: 
 - start generation for python