* fix warnings in generated code
* convert good comments to doxygen-style comments (i.e. add keywords)
* add NOTE, TODO, FIXME, BUG, or WARNING to important comments (easy to search for, and highlighted by some editors)
* remove code disabled by `#ifdef 0`, /*...*/, or //
* validate express schemas and part 21 files using [bnfparser2](http://bnfparser2.sourceforge.net/)
* remove macros when it makes sense to do so
* remove unused code - O3DB, IDL, etc
* tools/scripts to aid in examining express schemas
* update data probe - either
 *  replace interviews with Qt, or
 *  rewrite in python

