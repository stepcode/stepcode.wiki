## File AP238E2_aim_lf_20100903.exp
### Schema INTEGRATED_CNC_SCHEMA
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>16840</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>16840</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>14863</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>16340</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>16341</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16343</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>16209</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>16210</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16210</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16217</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>17070</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>11951</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>16857</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>16857</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>15120</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>15121</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>16941</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>14334</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14334</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14322</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14322</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14311</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14311</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>4416</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>17401</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>16900</td><td>Implicit downcast to measure_with_unit.</td></tr>
<tr><td>6349</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>6348</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>6347</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>6364</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>6363</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>6362</td><td>Implicit downcast to compound_representation_item.</td></tr>
<tr><td>17014</td><td>Implicit downcast to group.</td></tr>
<tr><td>14767</td><td>Possibly ambiguous implicit downcast (surface_curve?).</td></tr>
<tr><td>4034</td><td>Implicit downcast to pre_defined_item.</td></tr>
<tr><td>7334</td><td>Implicit downcast to group.</td></tr>
<tr><td>16751</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16752</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>16758</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16759</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>14417</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14417</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14411</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14411</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14405</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>14405</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE date_and_time_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE characterized_resource_definition: 
    ambiguous attribute "kind" from underlying type "action_resource_requirement".
WARNING: in SELECT TYPE date_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE approval_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE person_and_organization_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE organization_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE tolerance_select: 
    ambiguous attribute "tolerances" from underlying type "approximation_tolerance_parameter".
WARNING: in SELECT TYPE derived_property_select: 
    ambiguous attribute "definition" from underlying type "action_property".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA for schema INTEGRATED_CNC_SCHEMA
Running fedex_plus for INTEGRATED_CNC_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: known_source
	SUPERTYPE 1: external_source (principal supertype)
	SUPERTYPE 2: pre_defined_item

MULTIPLE INHERITANCE for entity: machining_process_sequence_relationship
	SUPERTYPE 1: machining_process_body_relationship (principal supertype)
	SUPERTYPE 2: sequential_method

MULTIPLE INHERITANCE for entity: vector_style
	SUPERTYPE 1: pre_defined_terminator_symbol (principal supertype)
	SUPERTYPE 2: curve_style

MULTIPLE INHERITANCE for entity: simple_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: literal_number
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: face_surface
	SUPERTYPE 1: face (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: rep_item_group
	SUPERTYPE 1: group (principal supertype)
	SUPERTYPE 2: representation_item

MULTIPLE INHERITANCE for entity: cartesian_transformation_operator
	SUPERTYPE 1: geometric_representation_item (principal supertype)
	SUPERTYPE 2: functionally_defined_transformation

MULTIPLE INHERITANCE for entity: unary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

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

MULTIPLE INHERITANCE for entity: comparison_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: machining_cutting_component
	SUPERTYPE 1: action_resource (principal supertype)
	SUPERTYPE 2: characterized_object

MULTIPLE INHERITANCE for entity: pre_defined_colour
	SUPERTYPE 1: pre_defined_item (principal supertype)
	SUPERTYPE 2: colour

MULTIPLE INHERITANCE for entity: externally_defined_tile_style
	SUPERTYPE 1: externally_defined_item (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: numeric_variable
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: variable

MULTIPLE INHERITANCE for entity: multiple_arity_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: edge_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: path

MULTIPLE INHERITANCE for entity: bounded_pcurve
	SUPERTYPE 1: pcurve (principal supertype)
	SUPERTYPE 2: bounded_curve

MULTIPLE INHERITANCE for entity: machining_rapid_movement
	SUPERTYPE 1: machining_process_executable (principal supertype)
	SUPERTYPE 2: machining_operation

MULTIPLE INHERITANCE for entity: machining_feature_sequence_relationship
	SUPERTYPE 1: machining_feature_relationship (principal supertype)
	SUPERTYPE 2: sequential_method

MULTIPLE INHERITANCE for entity: common_datum
	SUPERTYPE 1: composite_shape_aspect (principal supertype)
	SUPERTYPE 2: datum

MULTIPLE INHERITANCE for entity: binary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: machining_process_concurrent_relationship
	SUPERTYPE 1: machining_process_body_relationship (principal supertype)
	SUPERTYPE 2: concurrent_action_method

MULTIPLE INHERITANCE for entity: externally_defined_general_property
	SUPERTYPE 1: general_property (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: vertex_point
	SUPERTYPE 1: vertex (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: externally_defined_hatch_style
	SUPERTYPE 1: externally_defined_item (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: annotation_plane
	SUPERTYPE 1: annotation_occurrence (principal supertype)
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

MULTIPLE INHERITANCE for entity: dimension_text_associativity
	SUPERTYPE 1: text_literal (principal supertype)
	SUPERTYPE 2: mapped_item

MULTIPLE INHERITANCE for entity: pre_defined_point_marker_symbol
	SUPERTYPE 1: pre_defined_marker (principal supertype)
	SUPERTYPE 2: pre_defined_symbol

MULTIPLE INHERITANCE for entity: edge_curve
	SUPERTYPE 1: edge (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: expression_representation_item
	SUPERTYPE 1: representation_item (principal supertype)
	SUPERTYPE 2: generic_expression

MULTIPLE INHERITANCE for entity: externally_defined_feature_definition
	SUPERTYPE 1: feature_definition (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: machining_touch_probing
	SUPERTYPE 1: machining_process_executable (principal supertype)
	SUPERTYPE 2: machining_operation
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/schema.cc: In function ‘SDAI_Model_contents* GetModelContents(char*)’:
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/schema.cc:29:1: warning: control reaches end of non-void function [-Wreturn-type]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/scl/build_all/INTEGRATED_CNC_SCHEMA/SdaiINTEGRATED_CNC_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
