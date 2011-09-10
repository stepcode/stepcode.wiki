* Opportunities for testing
  * Run `fedex_plus` on IS schemas and on specially-crafted test schemas
  * Compile schema code
  * Test `p21read` 
     * `known good file` -> `output file 1` -> `output file 2`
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
     * Needs to be a markup file, and suitable for the github wiki
     * Current output is a markup file created by the bash script
