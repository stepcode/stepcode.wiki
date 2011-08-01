## 1 - Build SCL
### Required packages
```
cmake
bison
flex
```
### How to build
<pre>cd scl
mkdir build
cd build
cmake ..
make </pre>

## 2 - Then, you can
### Create c++ for a schema:
```
mkdir schema_name
cd schema_name
../bin/fedex_plus path/to/schema.exp
```

More options are available - see the man pages, and read comments in the various CMakeLists.txt files.