## File pdmnet.exp
### Schema PDM_SCHEMA
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>2130</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2489</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2490</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2426</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2427</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2427</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2148</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2149</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2768</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2769</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2776</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2777</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE date_and_time_item: 
    ambiguous attribute "items" from underlying type "applied_person_and_organization_assignment".
WARNING: in SELECT TYPE date_and_time_item: 
    ambiguous attribute "items" from underlying type "applied_organization_assignment".
WARNING: in SELECT TYPE date_item: 
    ambiguous attribute "items" from underlying type "applied_person_and_organization_assignment".
WARNING: in SELECT TYPE date_item: 
    ambiguous attribute "items" from underlying type "applied_organization_assignment".
WARNING: in SELECT TYPE approval_item: 
    ambiguous attribute "kind" from underlying type "contract".
WARNING: in SELECT TYPE person_and_organization_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE organization_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE organization_item: 
    ambiguous attribute "kind" from underlying type "document_file".
WARNING: in SELECT TYPE organization_item: 
    ambiguous attribute "items" from underlying type "applied_identification_assignment".
WARNING: in SELECT TYPE product_or_formation_or_definition: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/scl/build_all/PDM_SCHEMA for schema PDM_SCHEMA
Running fedex_plus for PDM_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: cartesian_transformation_operator
	SUPERTYPE 1: geometric_representation_item (principal supertype)
	SUPERTYPE 2: functionally_defined_transformation

MULTIPLE INHERITANCE for entity: measure_representation_item
	SUPERTYPE 1: representation_item (principal supertype)
	SUPERTYPE 2: measure_with_unit

MULTIPLE INHERITANCE for entity: document_file
	SUPERTYPE 1: document (principal supertype)
	SUPERTYPE 2: characterized_object
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:22:54: warning: unused variable ‘next10’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:23:14: warning: unused variable ‘next11’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:23:23: warning: unused variable ‘next12’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:23:32: warning: unused variable ‘next13’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:23:41: warning: unused variable ‘next14’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:23:50: warning: unused variable ‘next15’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:24:14: warning: unused variable ‘next16’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/schema.cc: In function ‘SDAI_Model_contents* GetModelContents(char*)’:
/opt/step/scl/build_all/PDM_SCHEMA/schema.cc:29:1: warning: control reaches end of non-void function [-Wreturn-type]
/opt/step/scl/build_all/PDM_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/scl/build_all/PDM_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/scl/build_all/PDM_SCHEMA/SdaiPDM_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
