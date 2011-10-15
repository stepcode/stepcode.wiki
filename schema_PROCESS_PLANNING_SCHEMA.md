## File AP240_aim_lf.exp
### Schema PROCESS_PLANNING_SCHEMA
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>11224</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12367</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12368</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12370</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>12246</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12247</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12247</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12254</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>1979</td><td>Implicit downcast to requirement_for_action_resource.</td></tr>
<tr><td>3397</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>11415</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>11416</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>3351</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>3390</td><td>Implicit downcast to placement.</td></tr>
<tr><td>11125</td><td>Possibly ambiguous implicit downcast (surface_curve?).</td></tr>
<tr><td>3018</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>12857</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12858</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12864</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12865</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE characterized_resource_definition: 
    ambiguous attribute "kind" from underlying type "action_resource_requirement".
WARNING: in SELECT TYPE contract_item: 
    ambiguous attribute "kind" from underlying type "fixture_assembly".
WARNING: in SELECT TYPE contract_item: 
    ambiguous attribute "kind" from underlying type "tool_assembly".
WARNING: in SELECT TYPE organization_item: 
    ambiguous attribute "kind" from underlying type "part_contract".
WARNING: in SELECT TYPE derived_property_select: 
    ambiguous attribute "definition" from underlying type "action_property".
WARNING: in SELECT TYPE product_or_formation_or_definition: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "controller".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "drawing".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "fixture_assembly".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "fixture_assembly_element".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "tool_assembly".
WARNING: in SELECT TYPE document_reference_item: 
    ambiguous attribute "kind" from underlying type "tool_assembly_element".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA for schema PROCESS_PLANNING_SCHEMA
Running fedex_plus for PROCESS_PLANNING_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: work_cell
	SUPERTYPE 1: applied_group_assignment (principal supertype)
	SUPERTYPE 2: action_resource

MULTIPLE INHERITANCE for entity: known_source
	SUPERTYPE 1: external_source (principal supertype)
	SUPERTYPE 2: pre_defined_item

MULTIPLE INHERITANCE for entity: face_surface
	SUPERTYPE 1: face (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: cartesian_transformation_operator
	SUPERTYPE 1: geometric_representation_item (principal supertype)
	SUPERTYPE 2: functionally_defined_transformation

MULTIPLE INHERITANCE for entity: bounded_surface_curve
	SUPERTYPE 1: surface_curve (principal supertype)
	SUPERTYPE 2: bounded_curve

MULTIPLE INHERITANCE for entity: instanced_feature
	SUPERTYPE 1: feature_definition (principal supertype)
	SUPERTYPE 2: shape_aspect

MULTIPLE INHERITANCE for entity: measure_representation_item
	SUPERTYPE 1: representation_item (principal supertype)
	SUPERTYPE 2: measure_with_unit

MULTIPLE INHERITANCE for entity: poly_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: edge_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: path

MULTIPLE INHERITANCE for entity: bounded_pcurve
	SUPERTYPE 1: pcurve (principal supertype)
	SUPERTYPE 2: bounded_curve

MULTIPLE INHERITANCE for entity: common_datum
	SUPERTYPE 1: composite_shape_aspect (principal supertype)
	SUPERTYPE 2: datum

MULTIPLE INHERITANCE for entity: externally_defined_general_property
	SUPERTYPE 1: general_property (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: vertex_point
	SUPERTYPE 1: vertex (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: externally_defined_class
	SUPERTYPE 1: externally_defined_item (principal supertype)
	SUPERTYPE 2: class

MULTIPLE INHERITANCE for entity: document_file
	SUPERTYPE 1: document (principal supertype)
	SUPERTYPE 2: characterized_object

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
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/test-scl/build_all/PROCESS_PLANNING_SCHEMA/SdaiPROCESS_PLANNING_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
