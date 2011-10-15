## File 15926-0002-lifecycle_integration.exp
### Schema LIFECYCLE_INTEGRATION_SCHEMA
<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA for schema LIFECYCLE_INTEGRATION_SCHEMA
Running fedex_plus for LIFECYCLE_INTEGRATION_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: multidimensional_property_space
	SUPERTYPE 1: property_space (principal supertype)
	SUPERTYPE 2: multidimensional_object

MULTIPLE INHERITANCE for entity: multidimensional_number
	SUPERTYPE 1: arithmetic_number (principal supertype)
	SUPERTYPE 2: multidimensional_object

MULTIPLE INHERITANCE for entity: multidimensional_number_space
	SUPERTYPE 1: number_space (principal supertype)
	SUPERTYPE 2: multidimensional_object

MULTIPLE INHERITANCE for entity: multidimensional_property
	SUPERTYPE 1: property (principal supertype)
	SUPERTYPE 2: multidimensional_object

MULTIPLE INHERITANCE for entity: multidimensional_scale
	SUPERTYPE 1: scale (principal supertype)
	SUPERTYPE 2: multidimensional_object

MULTIPLE INHERITANCE for entity: participating_role_and_domain
	SUPERTYPE 1: role_and_domain (principal supertype)
	SUPERTYPE 2: class_of_individual

MULTIPLE INHERITANCE for entity: class_of_relationship_with_signature
	SUPERTYPE 1: class_of_relationship (principal supertype)
	SUPERTYPE 2: relationship

MULTIPLE INHERITANCE for entity: enumerated_number_set
	SUPERTYPE 1: class_of_number (principal supertype)
	SUPERTYPE 2: enumerated_set_of_class

MULTIPLE INHERITANCE for entity: enumerated_property_set
	SUPERTYPE 1: class_of_property (principal supertype)
	SUPERTYPE 2: enumerated_set_of_class

MULTIPLE INHERITANCE for entity: class_of_class_of_relationship_with_signature
	SUPERTYPE 1: class_of_class_of_relationship (principal supertype)
	SUPERTYPE 2: class_of_relationship_with_signature
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiAll.cc:17:21: warning: unused variable ‘gr’ [-Wunused-variable]
/opt/step/test-scl/build_all/LIFECYCLE_INTEGRATION_SCHEMA/SdaiLIFECYCLE_INTEGRATION_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
