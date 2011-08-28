### Required packages

```
cmake
bison
flex
```
### How to build

```bash
cd scl
mkdir build
cd build
cmake ..
make
```

### Configuration options (append to the 'cmake ..' line):
  - -DBUILD_SCHEMAS="`path/to/schema.exp`;`path/to/schema2.exp`" 
    - For each schema listed, this
       -  generates c++
       -  compiles it into a library
       -  builds a 'p21read' program, which reads one step file and writes another. It may change whitespace or remove comments; otherwise, the input and output files are supposed to be identical. If they are not identical, either the file does not match the schema, or SCL generated incorrect source code.
    - Works with directories, as long as each directory has a single express file. Multiple files/directories are separated by semicolons.
  - -DDISABLE_P21READ=TRUE
    - disable p21read. probably not a useful option.
  - -DCMAKE_BUILD_TYPE=Release
    - this causes binaries to be built without debugging information
    - fedex_plus will be less verbose
    - fedex_plus debugging options such as -d8 will not be available
    - without this, cmake defaults to a Debug build

### Create c++ for a schema by hand:
```
mkdir schema_name
cd schema_name
../bin/fedex_plus path/to/schema.exp
```

More options are available - see the man pages, and read comments in the various CMakeLists.txt files.