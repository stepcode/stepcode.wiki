
## update - delta is not very useful

Its output files tend to contain large numbers of errors. It may be possible to write a script that limits the number of errors, but I haven't tried to do so.

### delta is available at http://delta.tigris.org/using_delta.html

`delta` finds the smallest file that still produces _interesting_ output, so that the code path can be found more easily

## examples of use of delta

### problem is found in the generated source code
* Copy the schema into an empty dir
* Edit and save the script `test1.sh`:

```bash
#!/bin/sh

if [ "x$1" = "x" ]; then
  f="AP214E3_2010.exp"  #this is the initial file name
else
  f=$1
fi

#update the full path to fedex_plus in the next line, as the script will be run from a different dir
/opt/scl/bld/bin/fedex_plus $f >/dev/null 2>&1

# The line below contains a string or pattern to be matched. 
# In this case, it occurs in several files - for speed, only check the smallest of them
grep -q "representation_relationship_with_transformation_      transformation_operator" SdaiAUTOMOTIVE_DESIGN.init.cc &> /dev/null 
```
* Verify that the script returns 0 for a match: `./test1.sh AP214E3_2010.exp; echo $?` should print `0`. This will take a while.
* Run delta from that directory: `delta -test=test1.sh -suffix=.exp AP214E3_2010.exp`. This will take a long while.

### problem is found in errors from fedex_plus
* Similar, but pipe fedex_plus output to grep instead of grepping files
* Note - delta's changes will probably cause other errors; this script does not check for that

```bash

#!/bin/sh

if [ "x$1" = "x" ]; then
  f="mim-lf.exp"
else
  f=$1
fi

/opt/scl/bld/bin/fedex_plus $f 2>&1 >/dev/null | grep -q "Redeclaration of line\.  Previous declaration was on line" &> /dev/null 
```