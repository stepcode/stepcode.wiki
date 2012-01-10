# python Generator

This wiki page gives a few hints to get started with the SCL python generator, to understand the design choices/implementation that have been made so far, to introduce the semantic mappings between an EXPRESS schema and the related python module, and at last to present a TODO list. Please report any issue, suggestion, patch, idea etc. on the SCL mailing list <http://groups.google.com/group/scl-dev> or email <tpaviot@gmail.com>.

# 1. Purpose of the python generator
So far, SCL is known to provide a program named `fedex_plus`. fedex_plus parses an EXPRESS schema, and generates C++ code that needs to be compiled in order to provide a C++ API to handle the schema.
The python generator aims at providing the same functionality for the python programming language: parsing any EXPRESS schema, and generating a python module giving access to all entities defined in the schema. This development branch then provides a binary named `fedex_python`, as well as a `SCL` python package, both enabling access to EXPRESS data represented in a schema (e.g. entities, local or/and global rules, db population etc).

# 2. Design Guidelines
ISO 10303 Part 22 defines a STEP API, named Standard Data Access Interface (SDAI), for C++ (Part 23), C (Part 24) and java (Part 27) programming languages. This gives a strong reference frame for the development of `fedex_plus`. Regarding other programming languages (e.g. ruby, scheme, lisp, python etc.), the ISO did not standardize any implementation. The following rules lead to the first public release of the python generator:

- 100% pure python: output of fedex_python should be 100% pure python code, that is to say that a basic python installation is required to use the generated python module, without any additional dependency to SCL C or C++ code;
- an EXPRESS interpreter: the syntax and semantics of the python code must be as close as possible to the original schema semantics, as well as to the EXPRESS syntax. As a result, the python code should work as a kind of ''EXPRESS interpreter'';
- strongly typed: whereas python is weakly typed, it appears necessary to implemented strong type checking of the arguments and parameters passed to the entity constructors, in order to check the quality of a set of instance or db population. 

# 3. How to get it
The python generator is still in a development stage, and has not been merged into the master branch yet. It is available in a development branch named tp/python-generator-dev.
Let's assume you have cloned the SCL git repository with:
`$ git clone git://github.com/mpictor/StepClassLibrary.git`

Then switch to the tp/python-generator-dev branch with:
<pre>
$ cd StepClassLibrary
$ git checkout tp/python-generator-dev
</pre>
Related code is available from the src/fedex_python directory.

fedex_python directory structure:
=================================
fedex_python
-----> CMakeLists.txt: the cmake base file in order to build/install SCL
-----> REAMDE.md: README file in the md syntax
-----> examples: some examples of what fedex_python should produce and how to deal with that
-----> python: python code of the SCL python package
-----> src: C/C++ code of the fedex_python program

# 4. How to build
## 4.1. Build fedex_python
By default, the build system will compile both fedex_plus and fedex_python.
First create a directory named `cmake-build` at the root StepClassLibrary directory:
<pre>
$ cd StepClassLibrary
$ mkdir cmake-build
$ cd cmake-build
</pre>
Then run cmake:
<pre>
$ cmake ..
</pre>
The Makefile is created and available in the ./cmake-build directory. Just compile:
`make`
You're done, the fedex_python program should be locate into ./cmake-build/bin/fedex_python. You can
try running it passing the `-v`parameter:
<pre>
$ ./fedex_python -v
Build info for ./fedex_python: git commit id v0.4-119-g075f67c, built at 23:38:08 on Jan  8 2012
http://github.com/mpictor/StepClassLibrary
</pre>

## 4.2. Install the SCL python package
The generated modules need the SCL package to be installed.
cd to the fedex_python/python directory:
`$ cd src/fedex_python/python`
And then run the install script with:
`$ python setup.py install``
To check that everything was fine, try to import the SCL package from a python prompt:
<pre>
$ python
>>> from SCL.SimpleDataTypes import *
>>> dir()
['BINARY', 'BOOLEAN', 'INTEGER', 'LOGICAL', 'NUMBER', 'REAL', 'STRING', 'Unknown', '__builtins__', '__doc__', '__name__', '__package__']
>>> 
</pre>
Everything is now ready for a first test.

# 5. Getting started
The following experiments are conducted with one simple example: the `test_simple_geometry` schema, defining three entities (point, vector and circle). Let's consider the file name for this schema is a_simple_schema.exp (if you want to run the following, copy/paste the content below and save it as `simple_schema.exp`.
<pre>
SCHEMA test_derived_attribute;

ENTITY point;
  x : REAL;
  y : REAL;
  z : REAL;
END_ENTITY;

ENTITY vector;
  vx : REAL;
  vy : REAL;
END_ENTITY;

ENTITY circle;
  centre : point;
  radius : REAL;
  axis : vector;
DERIVE
  area : REAL := PI*radius**2;
  perimeter : REAL := 2.0*PI*radius;

END_ENTITY;
END_SCHEMA;
</pre>

This schema was chosen because of its simplicity. The purpose is now to create data, from this definition, using the SCL python generator.

## 5.1. Process fedex_python over the EXPRESS schema
This is simply done by running:
<pre>
$ fedex_python derived_attribute.exp
Resolution successful.  Writing python output...
Finished writing files.
</pre>
fedex_python parsed the express file and generated a python module named test_derived_attribute.py:
<pre>
$ ls -l test_derived_attribute.py
-rw-r--r--  1 thomas  staff   2595  9 jan 16:48 test_derived_attribute.py
</pre>
We'll see later the contents of this file and the way fedex_python mapped EXPRESS to python semantics.
But now, let's play witht the generated module:
<pre>
$ python
>>> from test_derived_attribute import *
>>> dir()
</pre>
## 5.2. Create a circle instance from python

* Create a point
<pre>
>>> my_center = point(REAL(1),REAL(3),REAL(2))
</pre>
* Create a vector
<pre>
>>> my_axis = vector((REAL(10),REAL(9.5))
</pre>
* create a circle
<pre>
>>> my_circle = circle(my_center,REAL(10),my_axis)
</pre>
