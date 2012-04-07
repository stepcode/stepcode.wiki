## Created 2012-04-07
### Current as of commit [767a01a8](http://github.com/mpictor/StepClassLibrary/commit/767a01a8f003d836c630d915b07cdaec886b297f) --
<font color=grey>Commit Summary: Merge pull request #168 from mpictor/review/p21read_memleak_fixes<br>Author: Mark<br>Date: Sat, 7 Apr 2012 03:40:20 -0700</font>

----
### Summary
<table width=100%><tr><th>Schema</th><th>Generate</th><th>Build</th></tr><tr><td><a href=#ap239_arm_lf>Ap239_Arm_Lf</a></td><td><font color=green>PASS</font> in 3.5078s</td><td><font color=green>PASS</font> in 89.4056s</td></tr>
<tr><td><a href=#15926-0002-lifecycle_integration>15926-0002-Lifecycle_Integration</a></td><td><font color=green>PASS</font> in 0.589802s</td><td><font color=green>PASS</font> in 7.05305s</td></tr>
<tr><td><a href=#ap227>Ap227</a></td><td><font color=green>PASS</font> in 0.832344s</td><td><font color=green>PASS</font> in 16.1511s</td></tr>
<tr><td><a href=#AP214E3_2010>Ap214E3_2010</a></td><td><font color=green>PASS</font> in 1.92354s</td><td><font color=green>PASS</font> in 60.1153s</td></tr>
<tr><td><a href=#AP235_TC_engineering_properties_schema_20110222>Ap235_Tc_Engineering_Properties_Schema_20110222</a></td><td><font color=green>PASS</font> in 1.15996s</td><td><font color=green>PASS</font> in 33.8014s</td></tr>
<tr><td><a href=#AP240_aim_lf>Ap240_Aim_Lf</a></td><td><font color=green>PASS</font> in 1.09772s</td><td><font color=green>PASS</font> in 23.6225s</td></tr>
<tr><td><a href=#ap210e2_v1_40_mim_lf>Ap210E2_V1_40_Mim_Lf</a></td><td><font color=green>PASS</font> in 2.92177s</td><td><font color=green>PASS</font> in 81.9824s</td></tr>
<tr><td><a href=#242_n2813_mim_lf>242_N2813_Mim_Lf</a></td><td><font color=green>PASS</font> in 3.76269s</td><td><font color=green>PASS</font> in 110.85s</td></tr>
<tr><td><a href=#pdm_schema_12>Pdm_Schema_12</a></td><td><font color=green>PASS</font> in 0.761801s</td><td><font color=green>PASS</font> in 15.308s</td></tr>
<tr><td><a href=#ap203e2_mim_lf>Ap203E2_Mim_Lf</a></td><td><font color=green>PASS</font> in 1.90469s</td><td><font color=green>PASS</font> in 61.5087s</td></tr>
<tr><td><a href=#10303-219-AIM-long>10303-219-Aim-Long</a></td><td><font color=green>PASS</font> in 1.06757s</td><td><font color=green>PASS</font> in 16.8708s</td></tr>
<tr><td><a href=#10303-238-aim-long>10303-238-Aim-Long</a></td><td><font color=green>PASS</font> in 1.03864s</td><td><font color=green>PASS</font> in 21.7522s</td></tr>
<tr><td><a href=#ap238-aim-long>Ap238-Aim-Long</a></td><td><font color=green>PASS</font> in 1.02588s</td><td><font color=green>PASS</font> in 21.7607s</td></tr>
<tr><td><a href=#210e3_wip_v1_41_mim_lf>210E3_Wip_V1_41_Mim_Lf</a></td><td><font color=green>PASS</font> in 5.33505s</td><td><font color=green>PASS</font> in 122.705s</td></tr>
<tr><td><a href=#203wseds>203Wseds</a></td><td><font color=green>PASS</font> in 0.870316s</td><td><font color=green>PASS</font> in 14.5449s</td></tr>
<tr><td><a href=#part409cdts_wg3n2617mim_lf>Part409Cdts_Wg3N2617Mim_Lf</a></td><td><font color=red>FAIL</font> in 1.04957s</td><td>----</td></tr>
<tr><td><a href=#IFC2X3_TC1>Ifc2X3_Tc1</a></td><td><font color=green>PASS</font> in 1.18194s</td><td><font color=green>PASS</font> in 35.6558s</td></tr>
<tr><td><a href=#IFC2X4_RC3>Ifc2X4_Rc3</a></td><td><font color=green>PASS</font> in 1.38494s</td><td><font color=green>PASS</font> in 44.5137s</td></tr>
</table>

----
<a name="wiki-ap239_arm_lf"></a>
### Schema Ap239_Arm_Lf<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>2731</td><td>WARNING: Implicit downcast to geometric_coordinate_space.</td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date_time_item: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE date_or_date...</td></tr>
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
<tr><td>????</td><td>WARNING: in SELECT TYPE classification_item: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE csg_primitive: </td></tr>
<tr><td>????</td><td>WARNING: in SELECT TYPE plant_spatial_configuration_document_item: </td></tr>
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
<a name="wiki-10303-238-aim-long"></a>
### Schema 10303-238-Aim-Long<table width=100%><tr><td>Code generation succeeded with at least 5 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>11243</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12460</td><td>WARNING: Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
<tr><td>12461</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>12463</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>12931</td><td>WARNING: Implicit do...</td></tr>
</table></td></tr>
<tr><td>Code compilation succeeded with at least 1 warnings (ctest truncated output)<br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>27</td><td>warning: unused variable ‘next19’ [-Wunused-variable]</td></tr>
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
<a name="wiki-part409cdts_wg3n2617mim_lf"></a>
### Schema Part409Cdts_Wg3N2617Mim_Lf<table width=100%><tr><td>Code generation failed with 23 warnings and 13 errors <br>
<table border=1 width=100%>
<tr><th>Line</th><th>Text</th></tr>
<tr><td>21355</td><td>ERROR: Reference to undefined attribute single.</td></tr>
<tr><td>21362</td><td>ERROR: Reference to undefined attribute line.</td></tr>
<tr><td>21369</td><td>ERROR: Reference to undefined attribute quadrilateral.</td></tr>
<tr><td>21376</td><td>ERROR: Reference to undefined attribute triangle.</td></tr>
<tr><td>21386</td><td>ERROR: Reference to undefined attribute polygon.</td></tr>
<tr><td>21393</td><td>ERROR: Reference to undefined attribute hexahedron.</td></tr>
<tr><td>21400</td><td>ERROR: Reference to undefined attribute wedge.</td></tr>
<tr><td>21407</td><td>ERROR: Reference to undefined attribute tetrahedron.</td></tr>
<tr><td>21417</td><td>ERROR: Reference to undefined attribute pyramid.</td></tr>
<tr><td>16921</td><td>ERROR: Group reference of unusual expression </td></tr>
<tr><td>16921</td><td>ERROR: Attribute index_count cannot be referenced from a non-entity</td></tr>
<tr><td>16920</td><td>ERROR: Group reference of unusual expression </td></tr>
<tr><td>16920</td><td>ERROR: Attribute index_count cannot be referenced from a non-entity</td></tr>
<tr><td>16846</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>16838</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>16830</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>19957</td><td>WARNING: Implicit downcast to externally_defined_item.</td></tr>
<tr><td>27637</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>27639</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>27158</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>27158</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>27165</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>15784</td><td>WARNING: Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>22704</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>22705</td><td>WARNING: Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>19971</td><td>WARNING: Implicit downcast to externally_defined_item.</td></tr>
<tr><td>26611</td><td>WARNING: Indexing upon a select (maths_value), with mixed base types (aggregates and non-aggregates) and/or different aggregation types.</td></tr>
<tr><td>26629</td><td>WARNING: Indexing upon a select (maths_value), with mixed base types (aggregates and non-aggregates) and/or different aggregation types.</td></tr>
<tr><td>26648</td><td>WARNING: Indexing upon a select (maths_value), with mixed base types (aggregates and non-aggregates) and/or different aggregation types.</td></tr>
<tr><td>26657</td><td>WARNING: Indexing upon a select (maths_value), with mixed base types (aggregates and non-aggregates) and/or different aggregation types.</td></tr>
<tr><td>30487</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>30494</td><td>WARNING: Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>28252</td><td>WARNING: Unsupported language feature (indexing on a BINARY) at /opt/step/test-scl/src/express/expr.c:674</td></tr>
<tr><td>28281</td><td>WARNING: Unsupported language feature (indexing on a BINARY) at /opt/step/test-scl/src/express/expr.c:674</td></tr>
<tr><td>-</td><td><font color=red>-- maximum number of warnings printed --</font></td></tr>
</table></td></tr>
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
