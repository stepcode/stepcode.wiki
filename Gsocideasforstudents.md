# GSoC Ideas for Students
[back](http://github.com/mpictor/StepClassLibrary/wiki/Google) to main GSoC page

## Project: Develop and test STEP-COLLADA direct bi-directional translation

* Brief Explanation: Translate directly between the leading neutral formats for mechanical CAD (STEP) and digital content creation (Collada)

* Expected Results:   Use SCL and Collada open source code to develop a translator between STEP and COLLADA.   Round-trip test with validated files from both formats.   
 
* Knowledge Prerequisite:   SCL currently supports C++ and python code generation.     

## Project: Data Probe Application

* Brief Explanation: A data instance graphical editor and EXPRESS schema browser

* Expected Results:   An application called Data Probe in SCL was an Instance Editor, but relied on an obsolete UI toolkit, InterViews.   InterViews should be replaced by a modern toolkit like Qt, an IDE framework like Eclipse, or a web accessible front end.  Support for both graphical editing of EXPRESS-G diagrams and text editing of their attributes is desired, along with contextual help derived from the EXPRESS schema.

* Knowledge Prerequisite:   SCL supports C++, and recently python code generation.    EXPRESS is well documented and relevant portions can be learned, but independent access to ISO 10303-11:1994 through school is required.   Some experience with Qt (or similar), Eclipse (or similar), or HTML5 could be helpful.   

## Project: Test Coverage Generation and Reporting

* Brief Explanation: Generate an instance file library for test coverage of an EXPRESS schema 

* Expected Results:   Testing translators and other implementations based on SCL requires a library of test cases.     Given an EXPRESS schema, generate part21 files and validate them against the schema and analyze the test coverage of the part21reader.    Use random and/or structured generation methods to enhance test coverage.  

* Knowledge Prerequisite:   SCL currently supports C++ and python code generation.   


## Project: Generate Part28 XML schema and documents

* Brief Explanation: Generate a part28 XML schema from an EXPRESS schema and generate a part28read program 

* Expected Results:   Like how SCL already generates C++ and python libraries and a part21read program, extend the capability to the alternate part28 XML schema standard and a part28read program.    Develop an application that converts between part21 and part28.     

* Knowledge Prerequisite:   SCL currently supports C++ and python code generation.   EXPRESS is well documented and relevant portions can be learned, but independent access to ISO 10303-11:1994 and ISO 10303-28ed2 through school is required.   Otherwise, must sign a non-disclosure agreement.   

## Project: Database Persistence

* Brief Explanation: 

* Expected Results:   Implement database persistence of SCL instance data.    Use existing SDAI standard by extending SCL, or experiment with SQLite, NoSQL or other methods.   Develop a demonstration application that reads part21 instance data files and persists and manages them in a database.  

* Knowledge Prerequisite:   SCL currently supports C++ and python code generation.   Database implementation experience would be helpful.

----
Template
## Project: short description

* Brief Explanation: paragraph.

* Expected Results:  paragraph.

* Knowledge Prerequisite:  paragraph.

----
http://www.google.com/search?q=grammar+based+unit+testing+for+parsers