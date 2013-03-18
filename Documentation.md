## Please see http://stepcode.org for up-to-date information

### Doxygen
* [v0.2](http://mpictor.github.com/scl/0.2/doc.StepClassLibrary/doxygen-html/index.html)
* [v0.5](http://mpictor.github.com/scl/0.5/doc.StepClassLibrary/doxygen-html/index.html)

### Python
* [AP242](http://mpictor.github.com/scl/python/cd242/)

----
[Notes on the source code](Source-code-notes)

Reference Metamodel For The EXPRESS Information Modeling Language: [PDF](http://www.omg.org/spec/EXPRESS/1.0/PDF) and [web page](http://www.omg.org/spec/EXPRESS/1.0/)
### Text files in the root dir

[README](http://github.com/stepcode/stepcode/blob/master/README)

[TODO](http://github.com/stepcode/stepcode/blob/master/TODO)

[AUTHORS](http://github.com/stepcode/stepcode/blob/master/AUTHORS)

[ChangeLog](http://github.com/stepcode/stepcode/blob/master/ChangeLog)

[INSTALL](http://github.com/stepcode/stepcode/blob/master/INSTALL)

[NEWS](http://github.com/stepcode/stepcode/blob/master/NEWS)

## PDF/PS documentation from NIST
* contents of scl/doc:
 *  EXPTK_* (The express toolkit, src/express - the library that translates an express file into in-memory data structures)
      *     [Introduction And Overview - Libes93G.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Introduction_And_Overview_Libes93G.pdf) - 8 pages
      *     [Design And Implementation - Libes93B.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Design_And_Implementation_Libes93B.pdf) - 14 pages
      *     [Working Form - Clark92C.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Working_Form_Clark92C.pdf) - describes the data structures created in memory by libexpress when a schema is parsed. 62 pages. Partially outdated.
      *     [Lessons Learned - Libes92B.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Lessons_Learned_Libes92B.pdf) - 13 pages - lessons learned in previous versions of NIST's STEP-related tools
      *     [Requirements For Improvement - Libes93F.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Requirements_For_Improvement_Libes93F.pdf) - **outdated**
      *     [Updating Existing Applications - Libes.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Updating_Existing_Applications_Libes.pdf) - **outdated**
      *     [Using Applications - Libes93e.pdf](http://github.com/stepcode/stepcode/blob/master/doc/EXPTK_-_Using_Applications_Libes93E.pdf) - partially outdated - the "P21 Toolkit" no longer exists.
      *     [Fed-X The NIST EXPRESS Translator clark90g.pdf](http://github.com/stepcode/stepcode/blob/master/doc/Fed-X_The_NIST_EXPRESS_Translator_clark90g.pdf) - **outdated** - appears to be an early version of the _Working Form_ document above. References the N14 draft.
  *  Class Libraries
      *     [Reusable Software Component Design - morris91.pdf](http://github.com/stepcode/stepcode/blob/master/doc/VTS_-_Reusable_Software_Component_Design_-_morris91.pdf) - talks about the class libraries (src/cl*), as well as Data Probe.
      *     [sclnotes.pdf](http://github.com/stepcode/stepcode/blob/master/doc/sclnotes.pdf) - notes on the data structures used in the class libraries
  *  General
      *     [Design of SCL - sauder95.pdf](http://github.com/stepcode/stepcode/blob/master/doc/Design_of_SCL_-_sauder95.pdf)
  *  Uncategorized
      *     [VTS Requirements - morris91b.pdf](http://github.com/stepcode/stepcode/blob/master/doc/VTS_Requirements_-_morris91b.pdf)
      *     [Validating STEP Application Models -morris93.pdf](http://github.com/stepcode/stepcode/blob/master/doc/Validating_STEP_Application_Models_-_morris93.pdf)
      *     [A structural express editor - kramer92.pdf](http://github.com/stepcode/stepcode/blob/master/doc/A_structural_express_editor_-_kramer92.pdf)
      *     [Architecture for the VTS Software - morris92.pdf](http://github.com/stepcode/stepcode/blob/master/doc/Architecture_for_the_VTS_Software_-_morris92.pdf)
      *     [Data Probe Users Guide - sauder93.pdf](http://github.com/stepcode/stepcode/blob/master/doc/Data_Probe_Users_Guide_-_sauder93.pdf)
      *     [data probe - a tool for express-based data - morris93b.pdf](http://github.com/stepcode/stepcode/blob/master/doc/data_probe_-_a_tool_for_express-based_data_-_morris93b.pdf)
* others referenced in manpages, etc - need to locate and add to repo.
* ftp://ftp.nd.rl.ac.uk/pub/data_formats/NIST-software/docs/ appears to be an old archive. It includes files not available elsewhere, but they have been renamed and mostly refer to an older generation of NIST STEP tools that has very little resemblance to the tools currently found in SCL.

## Documentation that we need to create
* Changes we've made to source, as well as why
* How to use SCL from
  * C++
  * Python (some documentation [here](http://github.com/stepcode/stepcode/wiki/python-generator))
  * Other languages?

### text files included in the repo
[src/express/README](http://github.com/stepcode/stepcode/blob/master/src/express/README)

[src/cleditor/README](http://github.com/stepcode/stepcode/blob/master/src/cleditor/README)

[src/test/README](http://github.com/stepcode/stepcode/blob/master/src/test/README)

[src/exppp/README](http://github.com/stepcode/stepcode/blob/master/src/exppp/README)

[src/clstepcore/README](http://github.com/stepcode/stepcode/blob/master/src/clstepcore/README)

[src/clutils/README](http://github.com/stepcode/stepcode/blob/master/src/clutils/README)

[data/ap203/README](http://github.com/stepcode/stepcode/blob/master/data/ap203/README)

[src/clstepcore/dict-pic.txt](http://github.com/stepcode/stepcode/blob/master/src/clstepcore/dict-pic.txt)

[src/clstepcore/notes.txt](http://github.com/stepcode/stepcode/blob/master/src/clstepcore/notes.txt)

### original man pages, reformatted for the wiki
[dataprobe.1](dataprobe.1)

[fedex.1](fedex.1)

[fedex_plus.1](fedex_plus.1)

[mkProbe.1](mkProbe.1)