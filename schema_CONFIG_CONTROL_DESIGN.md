## File 203wseds.exp
### Schema CONFIG_CONTROL_DESIGN
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>4011</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5226</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5227</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>5096</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5097</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>5097</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>4332</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>4333</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>1680</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1688</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1699</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1708</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1719</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1731</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1748</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1760</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>1775</td><td>Possibly ambiguous implicit downcast (connected_face_set?).</td></tr>
<tr><td>3748</td><td>Possibly ambiguous implicit downcast (surface_curve?).</td></tr>
<tr><td>5740</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>5741</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5747</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>5748</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>2556</td><td>Implicit downcast to vertex_loop.</td></tr></table>

### Other text from Standard Error
<pre>
WARNING: in SELECT TYPE person_organization_item: 
    ambiguous attribute "frame_of_reference" from underlying type "product_definition".
WARNING: in SELECT TYPE person_organization_item: 
    ambiguous attribute "items" from underlying type "change_request".
WARNING: in SELECT TYPE person_organization_item: 
    ambiguous attribute "items" from underlying type "start_request".
WARNING: in SELECT TYPE approved_item: 
    ambiguous attribute "kind" from underlying type "contract".
WARNING: in SELECT TYPE approved_item: 
    ambiguous attribute "items" from underlying type "change".
WARNING: in SELECT TYPE approved_item: 
    ambiguous attribute "items" from underlying type "start_request".
WARNING: in SELECT TYPE approved_item: 
    ambiguous attribute "items" from underlying type "start_work".
WARNING: in SELECT TYPE date_time_item: 
    ambiguous attribute "kind" from underlying type "certification".
WARNING: in SELECT TYPE date_time_item: 
    ambiguous attribute "items" from underlying type "start_request".
WARNING: in SELECT TYPE date_time_item: 
    ambiguous attribute "items" from underlying type "change".
WARNING: in SELECT TYPE date_time_item: 
    ambiguous attribute "items" from underlying type "start_work".
</pre>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
[ 98%] Creating /opt/step/scl/build_all/CONFIG_CONTROL_DESIGN for schema CONFIG_CONTROL_DESIGN
[100%] Running fedex_plus for CONFIG_CONTROL_DESIGN...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: face_surface
	SUPERTYPE 1: face (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: cartesian_transformation_operator
	SUPERTYPE 1: geometric_representation_item (principal supertype)
	SUPERTYPE 2: functionally_defined_transformation

MULTIPLE INHERITANCE for entity: poly_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: edge_loop
	SUPERTYPE 1: loop (principal supertype)
	SUPERTYPE 2: path

MULTIPLE INHERITANCE for entity: vertex_point
	SUPERTYPE 1: vertex (principal supertype)
	SUPERTYPE 2: geometric_representation_item

MULTIPLE INHERITANCE for entity: edge_curve
	SUPERTYPE 1: edge (principal supertype)
	SUPERTYPE 2: geometric_representation_item
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/schema.cc: In function ‘SDAI_Model_contents* GetModelContents(char*)’:
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/schema.cc:29:1: warning: control reaches end of non-void function [-Wreturn-type]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/scl/build_all/CONFIG_CONTROL_DESIGN/SdaiCONFIG_CONTROL_DESIGN.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
