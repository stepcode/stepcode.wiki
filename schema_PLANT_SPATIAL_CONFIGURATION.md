## File ap227.exp
### Schema PLANT_SPATIAL_CONFIGURATION
### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE classification_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product".
WARNING: in SELECT TYPE csg_primitive: 
    ambiguous attribute "position" from underlying type "torus".
WARNING: in SELECT TYPE csg_primitive: 
    ambiguous attribute "position" from underlying type "right_circular_cone".
WARNING: in SELECT TYPE csg_primitive: 
    ambiguous attribute "position" from underlying type "right_circular_cylinder".
WARNING: in SELECT TYPE plant_spatial_configuration_document_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION for schema PLANT_SPATIAL_CONFIGURATION
Running fedex_plus for PLANT_SPATIAL_CONFIGURATION...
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

MULTIPLE INHERITANCE for entity: bounded_surface_curve
	SUPERTYPE 1: surface_curve (principal supertype)
	SUPERTYPE 2: bounded_curve

MULTIPLE INHERITANCE for entity: measure_representation_item
	SUPERTYPE 1: representation_item (principal supertype)
	SUPERTYPE 2: measure_with_unit

MULTIPLE INHERITANCE for entity: catalogue_connector
	SUPERTYPE 1: shape_aspect (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: poly_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: catalogue
	SUPERTYPE 1: document (principal supertype)
	SUPERTYPE 2: external_source

MULTIPLE INHERITANCE for entity: site
	SUPERTYPE 1: characterized_object (principal supertype)
	SUPERTYPE 2: property_definition

MULTIPLE INHERITANCE for entity: externally_defined_plant_item_definition
	SUPERTYPE 1: product_definition (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: descriptive_colour
	SUPERTYPE 1: colour (principal supertype)
	SUPERTYPE 2: descriptive_representation_item

MULTIPLE INHERITANCE for entity: edge_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: path

MULTIPLE INHERITANCE for entity: plant_item_connection
	SUPERTYPE 1: shape_aspect (principal supertype)
	SUPERTYPE 2: shape_aspect_relationship

MULTIPLE INHERITANCE for entity: bounded_pcurve
	SUPERTYPE 1: pcurve (principal supertype)
	SUPERTYPE 2: bounded_curve

MULTIPLE INHERITANCE for entity: piping_component_class
	SUPERTYPE 1: product_category (principal supertype)
	SUPERTYPE 2: characterized_object

MULTIPLE INHERITANCE for entity: interfering_shape_element
	SUPERTYPE 1: shape_aspect (principal supertype)
	SUPERTYPE 2: shape_aspect_relationship

MULTIPLE INHERITANCE for entity: externally_defined_classification
	SUPERTYPE 1: group (principal supertype)
	SUPERTYPE 2: externally_defined_item

MULTIPLE INHERITANCE for entity: stream_design_case
	SUPERTYPE 1: property_definition (principal supertype)
	SUPERTYPE 2: characterized_object

MULTIPLE INHERITANCE for entity: edge_curve
	SUPERTYPE 1: edge (principal supertype)
	SUPERTYPE 2: geometric_representation_item
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/schema.cc: In function ‘SDAI_Model_contents* GetModelContents(char*)’:
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/schema.cc:29:1: warning: control reaches end of non-void function [-Wreturn-type]
/opt/step/scl/build_all/PLANT_SPATIAL_CONFIGURATION/SdaiPLANT_SPATIAL_CONFIGURATION.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
