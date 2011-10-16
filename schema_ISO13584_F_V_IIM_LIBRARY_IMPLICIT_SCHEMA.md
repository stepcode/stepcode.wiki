## File N657_ISO13584_f_v_iim_library_implicit_schema.exp
### Schema ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA
<a name="fedex_plus_w">
### fedex_plus warnings
</a><table  width=100%><tr><th>Line</th><th>Message</th><tr><td>3825</td><td>Implicit downcast to data_type_bsu.</td></tr></table>

<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA for schema ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA
Running fedex_plus for ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: dictionary_external_item
	SUPERTYPE 1: content_item (principal supertype)
	SUPERTYPE 2: external_item

MULTIPLE INHERITANCE for entity: standard_data_protocol
	SUPERTYPE 1: data_protocol (principal supertype)
	SUPERTYPE 2: standard_protocol

MULTIPLE INHERITANCE for entity: non_standard_data_protocol
	SUPERTYPE 1: data_protocol (principal supertype)
	SUPERTYPE 2: non_standard_protocol

MULTIPLE INHERITANCE for entity: table_bsu
	SUPERTYPE 1: class_related_bsu (principal supertype)
	SUPERTYPE 2: table_identification
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:2327:208: warning: trigraph ??' ignored, use -trigraphs to enable [-Wtrigraphs]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:2327:288: warning: trigraph ??' ignored, use -trigraphs to enable [-Wtrigraphs]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:14: warning: unused variable ‘next11’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:23: warning: unused variable ‘next12’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:32: warning: unused variable ‘next13’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:41: warning: unused variable ‘next14’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:23:50: warning: unused variable ‘next15’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:14: warning: unused variable ‘next16’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:12:24: warning: unused variable ‘is’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiAll.cc:14:25: warning: unused variable ‘ri’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA/SdaiISO13584_F_V_IIM_LIBRARY_IMPLICIT_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
### end
