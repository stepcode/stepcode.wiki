## Created 2012-07-04
### Current as of commit [86ec3737](http://github.com/mpictor/StepClassLibrary/commit/86ec373711c385c0a851def9cdb13dc568a8beb3) --
<font color=grey>Commit Summary: Fixed segfault produced by alias_type_test.exp and cd209 schema.<br>Author: davyw<br>Date: Wed, 4 Jul 2012 22:15:50 +0200</font>

----
### Summary
<table width=100%><tr><th>Schema</th><th>Generate</th><th>Build</th></tr><tr><td><a href=#ap239_arm_lf>Ap239_Arm_Lf</a></td><td><font color=green>PASS</font> in 3.54895s</td><td><font color=green>PASS</font> in 100.074s</td></tr>
<tr><td><a href=#15926-0002-lifecycle_integration>15926-0002-Lifecycle_Integration</a></td><td><font color=green>PASS</font> in 1.38656s</td><td><font color=green>PASS</font> in 7.75633s</td></tr>
<tr><td><a href=#ap227>Ap227</a></td><td><font color=green>PASS</font> in 0.94947s</td><td><font color=green>PASS</font> in 18.9657s</td></tr>
<tr><td><a href=#AP214E3_2010>Ap214E3_2010</a></td><td><font color=green>PASS</font> in 2.03353s</td><td><font color=green>PASS</font> in 66.8265s</td></tr>
<tr><td><a href=#AP235_TC_engineering_properties_schema_20110222>Ap235_Tc_Engineering_Properties_Schema_20110222</a></td><td><font color=green>PASS</font> in 1.26777s</td><td><font color=green>PASS</font> in 35.7318s</td></tr>
<tr><td><a href=#AP240_aim_lf>Ap240_Aim_Lf</a></td><td><font color=green>PASS</font> in 1.15841s</td><td><font color=green>PASS</font> in 24.7157s</td></tr>
<tr><td><a href=#ap210e2_v1_40_mim_lf>Ap210E2_V1_40_Mim_Lf</a></td><td><font color=green>PASS</font> in 3.0377s</td><td><font color=green>PASS</font> in 90.063s</td></tr>
<tr><td><a href=#242_n2813_mim_lf>242_N2813_Mim_Lf</a></td><td><font color=green>PASS</font> in 4.16233s</td><td><font color=green>PASS</font> in 122.541s</td></tr>
<tr><td><a href=#pdm_schema_12>Pdm_Schema_12</a></td><td><font color=green>PASS</font> in 1.99752s</td><td><font color=green>PASS</font> in 16.88s</td></tr>
<tr><td><a href=#ap203e2_mim_lf>Ap203E2_Mim_Lf</a></td><td><font color=green>PASS</font> in 2.13313s</td><td><font color=green>PASS</font> in 68.3573s</td></tr>
<tr><td><a href=#10303-219-AIM-long>10303-219-Aim-Long</a></td><td><font color=green>PASS</font> in 1.04368s</td><td><font color=green>PASS</font> in 18.9099s</td></tr>
<tr><td><a href=#ap238-aim-long>Ap238-Aim-Long</a></td><td><font color=green>PASS</font> in 1.10733s</td><td><font color=green>PASS</font> in 23.8276s</td></tr>
<tr><td><a href=#210e3_wip_v1_41_mim_lf>210E3_Wip_V1_41_Mim_Lf</a></td><td><font color=green>PASS</font> in 4.61172s</td><td><font color=green>PASS</font> in 134.876s</td></tr>
<tr><td><a href=#203wseds>203Wseds</a></td><td><font color=green>PASS</font> in 3.02656s</td><td><font color=green>PASS</font> in 15.5499s</td></tr>
<tr><td><a href=#ap203>Ap203</a></td><td><font color=green>PASS</font> in 0.86084s</td><td><font color=green>PASS</font> in 15.715s</td></tr>
<tr><td><a href=#part409cdts_wg3n2617mim_lf>Part409Cdts_Wg3N2617Mim_Lf</a></td><td><font color=green>PASS</font> in 2.87748s</td><td><font color=green>PASS</font> in 110.759s</td></tr>
<tr><td><a href=#IFC2X3_TC1>Ifc2X3_Tc1</a></td><td><font color=green>PASS</font> in 1.34511s</td><td><font color=green>PASS</font> in 38.8255s</td></tr>
<tr><td><a href=#IFC2X4_RC3>Ifc2X4_Rc3</a></td><td><font color=green>PASS</font> in 1.44953s</td><td><font color=green>PASS</font> in 48.7378s</td></tr>
<tr><td><a href=#select_segfault_210e3>Select_Segfault_210E3</a></td><td><font color=green>PASS</font> in 0.688641s</td><td><font color=green>PASS</font> in 5.02617s</td></tr>
<tr><td><a href=#array_bounds_expr>Array_Bounds_Expr</a></td><td><font color=green>PASS</font> in 0.558958s</td><td><font color=green>PASS</font> in 0.832503s</td></tr>
</table>

----
<a name="wiki-ap239_arm_lf"></a>
### Schema Ap239_Arm_Lf<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>2731</td><td>WARNING: Implicit downcast to geometric_coordinate_space.</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: ambiguous attribute "assigned_resource" from underlying type "resource_as_realized_assignment".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: ambiguous attribute "assigned_resource" from underlying type "resource_item_assignment".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: ambiguous attribute "related_version" from underlying type "requirement_version_relationship".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: amb...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-15926-0002-lifecycle_integration"></a>
### Schema 15926-0002-Lifecycle_Integration<table width=100%><tr><td>Code generation succeeded with at least 0 warnings (ctest truncated output)</td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>29</td><td>warning: unused variable ‘next26’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-ap227"></a>
### Schema Ap227<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE classification_item: ambiguous attribute "frame_of_reference" from underlying type "product".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: ambiguous attribute "position" from underlying type "torus".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: ambiguous attribute "position" from underlying type "right_circular_cone".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: ambiguous attribute "position" from underlying type "right_circular_cylinder".</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE plant_spatial_configuration_document_item: ambiguous attribute "frame_of_reference" from underlying type "product".</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-AP214E3_2010"></a>
### Schema Ap214E3_2010<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>14082</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>14084</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>13875</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>13875</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>13881</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next20’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-AP235_TC_engineering_properties_schema_20110222"></a>
### Schema Ap235_Tc_Engineering_Properties_Schema_20110222<table width=100%><tr><td>Code generation succeeded with at least 3 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>5967</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>10942</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>10943</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>26</td><td>warning: unused variable ‘next16’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-AP240_aim_lf"></a>
### Schema Ap240_Aim_Lf<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>11224</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12367</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12368</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12370</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>12246</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next19’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-ap210e2_v1_40_mim_lf"></a>
### Schema Ap210E2_V1_40_Mim_Lf<table width=100%><tr><td>Code generation succeeded with at least 4 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>15796</td><td>WARNING: Implicit downcast to geometric_representation_context.</td></tr>
<tr><td>15795</td><td>WARNING: Implicit downcast to geometric_representation_context.</td></tr>
<tr><td>19035</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>18910</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignore...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-242_n2813_mim_lf"></a>
### Schema 242_N2813_Mim_Lf<table width=100%><tr><td>Code generation succeeded with at least 4 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>17560</td><td>WARNING: Indexing upon a select (datum_or_common_datum), with mixed base types (aggregates and non-aggregates) and/or different aggregation types.</td></tr>
<tr><td>33229</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>18831</td><td>WARNING: Implicit downcast to mated_part_relationship.</td></tr>
<tr><td>18832</td><td>WARNING: Implicit downcast to shape_aspect.</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wign...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-pdm_schema_12"></a>
### Schema Pdm_Schema_12<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>2261</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2628</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2629</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2631</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2566</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-ap203e2_mim_lf"></a>
### Schema Ap203E2_Mim_Lf<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>15505</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15507</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>15390</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15390</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15397</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-10303-219-AIM-long"></a>
### Schema 10303-219-Aim-Long<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>2277</td><td>WARNING: Implicit downcast to qualified_representation_item.</td></tr>
<tr><td>10240</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>11059</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>11060</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>11062</td><td>WARNING: Possibly am...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function re...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-ap238-aim-long"></a>
### Schema Ap238-Aim-Long<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>11243</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12460</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12461</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12463</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>12931</td><td>WARNING: Implicit downcast to uncertainty_measure_with_u...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next19’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-210e3_wip_v1_41_mim_lf"></a>
### Schema 210E3_Wip_V1_41_Mim_Lf<table width=100%><tr><td>Code generation succeeded with at least 4 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>6477</td><td>WARNING: Implicit downcast to inter_stratum_feature_edge_segment_template.</td></tr>
<tr><td>38950</td><td>WARNING: Implicit downcast to geometric_representation_context.</td></tr>
<tr><td>38949</td><td>WARNING: Implicit downcast to geometric_representation_context.</td></tr>
<tr><td>21471</td><td>WARNING: Indexing upon a select (datum_or_common_datum), with mixed base types ...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type q...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-203wseds"></a>
### Schema 203Wseds<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>4011</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5226</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5227</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>5096</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>5097</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next19’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-ap203"></a>
### Schema Ap203<table width=100%><tr><td>Code generation succeeded with at least 6 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>3824</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>4885</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>4886</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>4888</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>4363</td><td>WARNING: Implicit downcast to point_on_curve.</td></tr>
<tr><td>4786</td><td>WARNING: Possibly ambiguous implicit downcast (ori...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next19’ [-Wunused-variable]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-part409cdts_wg3n2617mim_lf"></a>
### Schema Part409Cdts_Wg3N2617Mim_Lf<table width=100%><tr><td>Code generation succeeded with at least 4 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>16846</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>16838</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>16830</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>19957</td><td>WARNING: Implicit downcast to externally_defined_item.</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 0 warnings (ctest truncated output)</td></tr>
</table>
----
<a name="wiki-IFC2X3_TC1"></a>
### Schema Ifc2X3_Tc1<table width=100%><tr><td>Code generation succeeded with at least 6 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>8618</td><td>WARNING: Implicit downcast to ifclocalplacement.</td></tr>
<tr><td>9259</td><td>WARNING: Implicit downcast to ifccurve.</td></tr>
<tr><td>8726</td><td>WARNING: Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>8727</td><td>WARNING: Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>4921</td><td>WARNING: Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4921</td><td>WARNING: Po...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-IFC2X4_RC3"></a>
### Schema Ifc2X4_Rc3<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>11534</td><td>WARNING: Implicit downcast to ifcmateriallayersetusage.</td></tr>
<tr><td>6204</td><td>WARNING: Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6204</td><td>WARNING: Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6207</td><td>WARNING: Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6207</td><td>WARNING: Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: type qualifiers ignored on function return type [-Wignored-qualifiers]</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-select_segfault_210e3"></a>
### Schema Select_Segfault_210E3<table width=100%><tr><td>Code generation succeeded with at least 0 warnings (ctest truncated output)</td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>49</td><td>warning: ...</td></tr>
</table></td></tr>
</table>
----
<a name="wiki-array_bounds_expr"></a>
### Schema Array_Bounds_Expr<table width=100%><tr><td>Code generation succeeded with 0 warnings </td></tr>
<tr><td>Code compilation succeeded with 0 warnings </td></tr>
</table>
