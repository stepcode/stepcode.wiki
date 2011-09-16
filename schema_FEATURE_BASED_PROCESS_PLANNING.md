## File AP224E3_wg3n1941.exp
### Schema FEATURE_BASED_PROCESS_PLANNING
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>8437</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>9232</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>9233</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>9235</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>9109</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>9110</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>9110</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>9117</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>8536</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>8537</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2600</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>2641</td><td>Implicit downcast to placement.</td></tr>
<tr><td>8338</td><td>Possibly ambiguous implicit downcast (surface_curve?).</td></tr>
<tr><td>2255</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>9598</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>9599</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>9605</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>9606</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE product_or_formation_or_definition: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING for schema FEATURE_BASED_PROCESS_PLANNING
Running fedex_plus for FEATURE_BASED_PROCESS_PLANNING...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: known_source
	SUPERTYPE 1: external_source (principal supertype)
	SUPERTYPE 2: pre_defined_item

MULTIPLE INHERITANCE for entity: face_surface
	SUPERTYPE 1: face (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: cartesian_transformation_operator
	SUPERTYPE 1: geometric_representation_item (principal supertype)
	SUPERTYPE 2: functionally_defined_transformation

MULTIPLE INHERITANCE for entity: instanced_feature
	SUPERTYPE 1: feature_definition (principal supertype)
	SUPERTYPE 2: shape_aspect

MULTIPLE INHERITANCE for entity: measure_representation_item
	SUPERTYPE 1: representation_item (principal supertype)
	SUPERTYPE 2: measure_with_unit

MULTIPLE INHERITANCE for entity: ordered_part
	SUPERTYPE 1: action_assignment (principal supertype)
	SUPERTYPE 2: characterized_object

MULTIPLE INHERITANCE for entity: edge_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: path

MULTIPLE INHERITANCE for entity: externally_defined_general_property
	SUPERTYPE 1: general_property (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: vertex_point
	SUPERTYPE 1: vertex (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: externally_defined_dimension_definition
	SUPERTYPE 1: externally_defined_item (principal supertype)
	SUPERTYPE 2: dimensional_size

MULTIPLE INHERITANCE for entity: externally_defined_class
	SUPERTYPE 1: externally_defined_item (principal supertype)
	SUPERTYPE 2: class

MULTIPLE INHERITANCE for entity: document_file
	SUPERTYPE 1: characterized_object (principal supertype)
	SUPERTYPE 2: document

MULTIPLE INHERITANCE for entity: edge_curve
	SUPERTYPE 1: edge (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: externally_defined_feature_definition
	SUPERTYPE 1: feature_definition (principal supertype)
	SUPERTYPE 2: externally_defined_item
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:24:14: warning: unused variable ‘next16’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/schema.cc: In function ‘SDAI_Model_contents* GetModelContents(char*)’:
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/schema.cc:29:1: warning: control reaches end of non-void function [-Wreturn-type]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/scl/build_all/FEATURE_BASED_PROCESS_PLANNING/SdaiFEATURE_BASED_PROCESS_PLANNING.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
