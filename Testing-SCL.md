* Opportunities for testing
  * Run `fedex_plus` on IS schemas and on specially-crafted test schemas
     * We have BNF and WSN representations of EXPRESS, so it should be possible to automate the generation of schemas that are definitely good and definitely bad. Generate thousands, and run fedex on each and ensure that it passes or fails as it should.
  * Compile schema code
  * Test `p21read` 
     * `known good file` -> `output file 1` -> `output file 2`
         * Use Craig Lanning's Express Engine to verify that the input and output comply with the schema.
     * Will `p21read` create `output file 2` from `output file 1`? If so,
     * Compare input with both outputs. Acceptable differences (how to filter?):
         *  add or remove newlines
         *  add or remove comments
         *  other whitespace
  * Other apps described in [src/test/README](https://github.com/mpictor/StepClassLibrary/blob/master/src/test/README#L38)
  * Other?

* Methodology
  * Automate for ease of use and to reduce or eliminate human error
  * Automation via:
     * bash script (current)
     * python (easy to use, cross-platform)
     * cmake  (cross-platform, requires no additional software)
         * ctest is included with cmake
  * Output
     * Preferrably a markup file, and suitable for the github wiki
     * Current output is a markup file created by the bash script
         * includes number of errors, link to error text
     * include runtime for fedex_plus, gcc, p21read
     * lump similar errors/warnings together, listing the affected schemas, to aid prioritization
