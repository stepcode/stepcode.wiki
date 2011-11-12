## File IFC2X3_TC1.exp
### Schema IFC2X3
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>8618</td><td>Implicit downcast to ifclocalplacement.</td></tr>
<tr><td>9259</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>8726</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>8727</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>4921</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4921</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>9047</td><td>Possibly ambiguous implicit downcast (ifcvector?).</td></tr>
<tr><td>9047</td><td>Possibly ambiguous implicit downcast (ifcvector?).</td></tr>
<tr><td>9054</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>5752</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>6327</td><td>Implicit downcast to ifccurve.</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE ifcunit: 
    ambiguous attribute "unittype" from underlying type "ifcnamedunit".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
[ 50%] Built target express
[ 50%] Built target libexppp
[ 87%] Built target fedex_plus
Scanning dependencies of target generate_cpp_IFC2X3_TC1
[ 87%] Creating /opt/step/test-scl/build_all/IFC2X3_TC1 for schema IFC2X3_TC1
[ 87%] Running fedex_plus for IFC2X3_TC1...
Resolution successful.  Writing C++ output...
Finished writing files.
[100%] Built target generate_cpp_IFC2X3_TC1
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_all/IFC2X3_TC1/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/test-scl/build_all/IFC2X3_TC1/SdaiIFC2X3.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
