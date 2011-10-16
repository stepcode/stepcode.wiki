## File ISO13584_g_m_iim_library_implicit_schema.exp
### Schema ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>10441</td><td>Implicit downcast to explicit_model_class_extension.</td></tr>
<tr><td>9175</td><td>Implicit downcast to int_measure_type.</td></tr>
<tr><td>9184</td><td>Implicit downcast to int_measure_type.</td></tr>
<tr><td>3126</td><td>Implicit downcast to data_type_bsu.</td></tr>
<tr><td>3123</td><td>Implicit downcast to data_type_bsu.</td></tr>
<tr><td>10309</td><td>Implicit downcast to data_type_bsu.</td></tr>
<tr><td>6298</td><td>Implicit downcast to context_dependent_property_value.</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE null_or_int_level_spec_value: 
    ambiguous attribute "values" from underlying type "int_level_spec_value".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA for schema ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA
Running fedex_plus for ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: binary_table_expression
	SUPERTYPE 1: table_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: binary_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: unary_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: binary_class_instance_expression
	SUPERTYPE 1: class_instance_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: simple_entity_instance_expression
	SUPERTYPE 1: entity_instance_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: simple_class_instance_expression
	SUPERTYPE 1: class_instance_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: simple_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: boolean_literal
	SUPERTYPE 1: simple_boolean_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: self_property_semantics
	SUPERTYPE 1: self_variable_semantics (principal supertype)
	SUPERTYPE 2: property_semantics

MULTIPLE INHERITANCE for entity: simple_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: literal_number
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: class_instance_literal
	SUPERTYPE 1: simple_class_instance_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: unary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: value_function
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: interval_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: concat_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: simple_level_spec_expression
	SUPERTYPE 1: level_spec_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: level_spec_literal
	SUPERTYPE 1: simple_level_spec_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: table_content
	SUPERTYPE 1: content_item (principal supertype)
	SUPERTYPE 2: table_extension

MULTIPLE INHERITANCE for entity: rdb_table_content
	SUPERTYPE 1: table_content (principal supertype)
	SUPERTYPE 2: rdb_table_extension

MULTIPLE INHERITANCE for entity: class_instance_variable
	SUPERTYPE 1: simple_class_instance_expression (principal supertype)
	SUPERTYPE 2: generic_variable

MULTIPLE INHERITANCE for entity: dictionary_external_item
	SUPERTYPE 1: content_item (principal supertype)
	SUPERTYPE 2: external_item

MULTIPLE INHERITANCE for entity: comparison_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: multiple_arity_table_expression
	SUPERTYPE 1: table_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: boolean_defined_function
	SUPERTYPE 1: defined_function (principal supertype)
	SUPERTYPE 2: boolean_expression

MULTIPLE INHERITANCE for entity: in_rdb_table_boolean_expression
	SUPERTYPE 1: multiple_arity_generic_expression (principal supertype)
	SUPERTYPE 2: boolean_defined_function
	SUPERTYPE 3: sql_mappable_defined_function

MULTIPLE INHERITANCE for entity: item_class_case_of
	SUPERTYPE 1: item_class (principal supertype)
	SUPERTYPE 2: a_priori_semantic_relationship

MULTIPLE INHERITANCE for entity: component_class_case_of
	SUPERTYPE 1: item_class_case_of (principal supertype)
	SUPERTYPE 2: component_class

MULTIPLE INHERITANCE for entity: multiple_arity_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: multiple_arity_class_instance_expression
	SUPERTYPE 1: class_instance_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: numeric_variable
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: variable

MULTIPLE INHERITANCE for entity: lib_feature_instance
	SUPERTYPE 1: dic_feature_instance (principal supertype)
	SUPERTYPE 2: lib_item_instance

MULTIPLE INHERITANCE for entity: standard_data_protocol
	SUPERTYPE 1: data_protocol (principal supertype)
	SUPERTYPE 2: standard_protocol

MULTIPLE INHERITANCE for entity: unary_table_expression
	SUPERTYPE 1: table_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: length_function
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: instance_comparison_equal
	SUPERTYPE 1: binary_generic_expression (principal supertype)
	SUPERTYPE 2: boolean_defined_function

MULTIPLE INHERITANCE for entity: level_spec_variable
	SUPERTYPE 1: simple_level_spec_expression (principal supertype)
	SUPERTYPE 2: generic_variable

MULTIPLE INHERITANCE for entity: multiple_arity_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: index_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: exists_value
	SUPERTYPE 1: unary_generic_expression (principal supertype)
	SUPERTYPE 2: boolean_defined_function

MULTIPLE INHERITANCE for entity: boolean_variable
	SUPERTYPE 1: simple_boolean_expression (principal supertype)
	SUPERTYPE 2: variable

MULTIPLE INHERITANCE for entity: table_element
	SUPERTYPE 1: class_related_dictionary_element (principal supertype)
	SUPERTYPE 2: table_specification

MULTIPLE INHERITANCE for entity: entity_instance_variable
	SUPERTYPE 1: simple_entity_instance_expression (principal supertype)
	SUPERTYPE 2: generic_variable

MULTIPLE INHERITANCE for entity: library_in_standard_format
	SUPERTYPE 1: library (principal supertype)
	SUPERTYPE 2: dictionary_in_standard_format

MULTIPLE INHERITANCE for entity: binary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: simple_table_expression
	SUPERTYPE 1: table_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: table_literal
	SUPERTYPE 1: simple_table_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: entity_instance_literal
	SUPERTYPE 1: simple_entity_instance_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: format_function
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: select_expression
	SUPERTYPE 1: table_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: unary_class_instance_expression
	SUPERTYPE 1: class_instance_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: unary_class_instance_constructor
	SUPERTYPE 1: class_instance_constructor (principal supertype)
	SUPERTYPE 2: unary_class_instance_expression

MULTIPLE INHERITANCE for entity: lib_component_instance
	SUPERTYPE 1: dic_component_instance (principal supertype)
	SUPERTYPE 2: lib_item_instance

MULTIPLE INHERITANCE for entity: table_variable
	SUPERTYPE 1: simple_table_expression (principal supertype)
	SUPERTYPE 2: generic_variable

MULTIPLE INHERITANCE for entity: illustration
	SUPERTYPE 1: dialogue_resource (principal supertype)
	SUPERTYPE 2: graphics

MULTIPLE INHERITANCE for entity: substring_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: binary_class_instance_constructor
	SUPERTYPE 1: class_instance_constructor (principal supertype)
	SUPERTYPE 2: binary_class_instance_expression

MULTIPLE INHERITANCE for entity: lib_material_instance
	SUPERTYPE 1: dic_material_instance (principal supertype)
	SUPERTYPE 2: lib_item_instance

MULTIPLE INHERITANCE for entity: feature_class_case_of
	SUPERTYPE 1: item_class_case_of (principal supertype)
	SUPERTYPE 2: feature_class

MULTIPLE INHERITANCE for entity: multiple_arity_class_instance_constructor
	SUPERTYPE 1: class_instance_constructor (principal supertype)
	SUPERTYPE 2: multiple_arity_class_instance_expression

MULTIPLE INHERITANCE for entity: non_standard_data_protocol
	SUPERTYPE 1: data_protocol (principal supertype)
	SUPERTYPE 2: non_standard_protocol

MULTIPLE INHERITANCE for entity: table_bsu
	SUPERTYPE 1: class_related_bsu (principal supertype)
	SUPERTYPE 2: table_identification

MULTIPLE INHERITANCE for entity: rdb_table_element
	SUPERTYPE 1: table_element (principal supertype)
	SUPERTYPE 2: rdb_table_specification

MULTIPLE INHERITANCE for entity: simple_string_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: string_literal
	SUPERTYPE 1: simple_string_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: material_class_case_of
	SUPERTYPE 1: item_class_case_of (principal supertype)
	SUPERTYPE 2: material_class

MULTIPLE INHERITANCE for entity: string_variable
	SUPERTYPE 1: simple_string_expression (principal supertype)
	SUPERTYPE 2: variable
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:5966:212: warning: trigraph ??' ignored, use -trigraphs to enable [-Wtrigraphs]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:5966:294: warning: trigraph ??' ignored, use -trigraphs to enable [-Wtrigraphs]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:41: warning: unused variable ‘next14’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:50: warning: unused variable ‘next15’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:14: warning: unused variable ‘next16’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiISO13584_G_M_IIM_LIBRARY_IMPLICIT_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
