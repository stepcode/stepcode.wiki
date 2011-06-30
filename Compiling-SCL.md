## 1 - Build SCL
### Required packages
csh
autotools
bison
flex
### How to build
<pre>cd scl
./configure --with-arch=arch</pre>
Note - this configures, builds, and installs SCL. All files are installed in *arch*.

## 2 - Then, you can
### Create a schema library:
```./arch/bin/mkProbe -l express-file.exp schema-name```
### Create a Part21 file reader-writer:
```./arch/bin/mkProbe -p express-file.exp schema-name```

More options are available - see the man pages, README.scl, INSTALL, and whatsnew*.txt