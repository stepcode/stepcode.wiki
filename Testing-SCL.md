### Opportunities for testing
* Run `fedex_plus` on IS schemas and on specially-crafted test schemas **(done)**
   * We have BNF and WSN representations of EXPRESS, so it should be possible to automate the generation of schemas that are definitely good and definitely bad. Generate thousands, and run fedex on each and ensure that it passes or fails as it should.
   * Verify usable schemas (i.e. APs, IFC, etc) using [bnfparser2](http://bnfparser2.sourceforge.net/)
* Compile schema code  **(done)**
* Test `p21read`: `known good file` -> `output file`  **(done)**
   *  Will `p21read` create `output file` from `known good file`? If so,
       * Use Craig Lanning's [Express Engine](http://sourceforge.net/projects/exp-engine/files/expresso/) to verify that the input and output comply with the schema: `$ ./expresso --validate -source-schema path/to/schema.exp -input-encoding p21 -input path/to/p21.stp`
       * Compare input with both outputs, using Craig Lanning's [STEP Instance File Diff Tool](http://step-toybox.sourceforge.net/p21diff.html) and the schema
       * Use bnfparser2 on the part 21 files as well?
* Other apps described in [src/test/README](https://github.com/mpictor/StepClassLibrary/blob/master/src/test/README#L38)
* Other?

### Methodology
* Automate for ease of use and to reduce or eliminate human error
* Automation via:
   * bash script **(done)**
   * cmake  (cross-platform, requires no additional software)  **(done)**
   * python (easy to use, cross-platform) (to replace bash script?)
* Output
   * Preferrably a markup file, and suitable for the github wiki
   * Current output is 
       * **bash script:** markup files for github wiki; includes number of errors, links to error text
       * **ctest script:** automatically uploaded to my.cdash.org
   * include execution time for fedex_plus, gcc, p21read (ctest does this)
   * lump similar errors/warnings together, listing the affected schemas, to aid prioritization
       * this would be nice, but requires that the test script be able to recognize all of SCL's error messages
       * number the error messages, like MSVC does, to make parsing them easier?
