## Sun Aug 28 14:19:16 EDT 2011
### git log:
<pre>commit a60d94174935ad583cb62267c3ca4703e7c2b9ca (HEAD, origin/master, origin/HEAD, master)
Merge: 2c8cbc3 539aee9
Author: Mark <mpictor@gmail.com>
Date:   Thu Aug 25 14:29:39 2011 -0700

    Merge pull request #46 from mpictor/refactor/rb/mingw
    
    Refactor/rb/mingw - port to windows (mingw, not MSVC)
</pre>
### Some fedex_plus warnings may not be listed, but they are counted.
The files this data came from can be downloaded [here](https://github.com/downloads/mpictor/StepClassLibrary/schema_errors_and_warnings.zip)
<table border=1>
<tr><td><table width=100%><tr><th>Schema AP203_CONFIGURATION_CONTROLLED_3D_DESIGN_OF_MECHANICAL_PARTS_AND_ASSEMBLIES_MIM_LF</th></tr><tr><td>
ap203e2_mim_lf.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>10 warnings</font></td><td><font color=red>17 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>15505</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15507</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>15390</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15390</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>15397</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>10418</td><td>Possibly ambiguous implicit downcast (defined_symbol?).</td></tr>
<tr><td>13952</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>13953</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>16344</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>16351</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr></table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>11634</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14003</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14001</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>13999</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>16289</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>16286</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14032</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14033</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14031</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14019</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14017</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>14015</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>16316</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>16304</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>16303</td><td>Query expression source must be an aggregate.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema AP209_MULTIDISCIPLINARY_ANALYSIS_AND_DESIGN_MIM_LF</th></tr><tr><td>
part409cdts_wg3n2617mim_lf.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>4 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>10796</td><td>Redeclaration of line.  Previous declaration was on line 641.</td></tr>
<tr><td>19172</td><td>Redeclaration of volume.  Previous declaration was on line 151.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema AP242_MANAGED_MODEL_BASED_3D_ENGINEERING_MIM_LF</th></tr><tr><td>
ap242_managed_model_based_3d_engineering_mim_lf.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>8 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>4027</td><td>Redeclaration of line.  Previous declaration was on line 1573.</td></tr>
<tr><td>4313</td><td>Redeclaration of plane.  Previous declaration was on line 1576.</td></tr>
<tr><td>15504</td><td>Redeclaration of contacting_feature.  Previous declaration was on line 1563.</td></tr>
<tr><td>17019</td><td>Redeclaration of point.  Previous declaration was on line 1577.</td></tr>
<tr><td>35098</td><td>Return type or local variable requires type label in `validate_dependently_instantiable_entity_data_types'</td></tr>
<tr><td>35100</td><td>Return type or local variable requires type label in `validate_dependently_instantiable_entity_data_types'</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema AUTOMOTIVE_DESIGN</th></tr><tr><td>
AP214E3_2010.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>259 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>16 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile p21read)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>0 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>14082</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>14084</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>13875</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>13875</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>13881</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>10121</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>6668</td><td>Implicit downcast to connected_face_sub_set.</td></tr>
<tr><td>6666</td><td>Implicit downcast to connected_face_sub_set.</td></tr>
<tr><td>6666</td><td>Implicit downcast to connected_face_sub_set.</td></tr>
<tr><td>3612</td><td>Implicit downcast to surface_curve_swept_area_solid.</td></tr>
<tr><td>3611</td><td>Implicit downcast to surface_curve_swept_area_solid.</td></tr>
<tr><td>11948</td><td>Implicit downcast to subface.</td></tr>
<tr><td>12599</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>12600</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>15292</td><td>Implicit downcast to externally_defined_item.</td></tr>
<tr><td>13279</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>13280</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr>
<tr><td>15390</td><td>Implicit downcast to externally_defined_item.</td></tr>
<tr><td>15395</td><td>Implicit downcast to externally_defined_item.</td></tr>
<tr><td>14809</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>14816</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>8126</td><td>Implicit downcast to personal_address.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema CONFIG_CONTROL_DESIGN</th></tr><tr><td>
203wseds.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>34 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>13 warnings</font></td><td><font color=red>7 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>4011</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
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
<tr><td>2556</td><td>Implicit downcast to vertex_loop.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema EXAMPLE_SCHEMA</th></tr><tr><td>
example.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>34 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile p21read)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>0 errors</font></td></tr>
</table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema IFC2X3</th></tr><tr><td>
IFC2X3_TC1.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>15 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>12 warnings</font></td><td><font color=red>7 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>8618</td><td>Implicit downcast to ifclocalplacement.</td></tr>
<tr><td>9259</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>8726</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>8727</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>4921</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4921</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>4924</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>9047</td><td>Possibly ambiguous implicit downcast (ifcvector?).</td></tr>
<tr><td>9047</td><td>Possibly ambiguous implicit downcast (ifcvector?).</td></tr>
<tr><td>9054</td><td>Possibly ambiguous implicit downcast (ifcdirection?).</td></tr>
<tr><td>5752</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>6327</td><td>Implicit downcast to ifccurve.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema IFC2X4_RC2</th></tr><tr><td>
IFC2X4_RC2.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>8 warnings</font></td><td><font color=red>8 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>11229</td><td>Implicit downcast to ifcmateriallayersetusage.</td></tr>
<tr><td>11491</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>11497</td><td>Implicit downcast to ifccurve.</td></tr>
<tr><td>6131</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6131</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6134</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6134</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr>
<tr><td>6134</td><td>Possibly ambiguous implicit downcast (ifccurve?).</td></tr></table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>7874</td><td>Group reference of unusual expression </td></tr>
<tr><td>7874</td><td>Attribute upperindexoncontrolpoints cannot be referenced from a non-entity</td></tr>
<tr><td>7884</td><td>Group reference of unusual expression </td></tr>
<tr><td>7884</td><td>Attribute uupper cannot be referenced from a non-entity</td></tr>
<tr><td>7884</td><td>Group reference of unusual expression </td></tr>
<tr><td>7884</td><td>Attribute vupper cannot be referenced from a non-entity</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema PDM_SCHEMA</th></tr><tr><td>
pdmnet.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>22 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>22 warnings</font></td><td><font color=red>7 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>2130</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2489</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2490</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2426</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2427</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2427</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2148</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2149</td><td>Possibly ambiguous implicit downcast (direction?).</td></tr>
<tr><td>2768</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2769</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2776</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr>
<tr><td>2777</td><td>Possibly ambiguous implicit downcast (vector?).</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema PLANT_SPATIAL_CONFIGURATION</th></tr><tr><td>
ap227.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>5 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>15 warnings</font></td><td><font color=red>7 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema SELECT_SCHEMA</th></tr><tr><td>
select.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>0 warnings</font></td><td><font color=red>0 errors</font></td></tr>
<tr><td><b>gcc (compile lib)</b></td><td><font color=blue>27 warnings</font></td><td><font color=red>7 errors</font></td></tr>
</table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema FEATURE_BASED_PROCESS_PLANNING</th></tr><tr><td>
AP224E3_wg3n1941.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>18 warnings</font></td><td><font color=red>6 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>8437</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr>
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
<tr><td>9606</td><td>Possibly ambiguous implicit downcast (oriented_path?).</td></tr></table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>7573</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>7578</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>7583</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>7588</td><td>Query expression source must be an aggregate.</td></tr></table></td></tr>
</table></td></tr>
<tr><td><table width=100%><tr><th>Schema INTEGRATED_CNC_SCHEMA</th></tr><tr><td>
AP238E2_aim_lf_20100903.exp</td></tr><tr><td><table border=1>
<tr><td><b>fedex_plus (generate c++)</b></td><td><font color=blue>46 warnings</font></td><td><font color=red>4 errors</font></td></tr>
</table></td></tr>
<tr><td><font color=blue>fedex_plus warnings</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>16840</td><td>Implicit downcast to measure_with_unit.</td></tr>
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
<tr><td>14405</td><td>Possibly ambiguous implicit downcast (defined_character_glyph?).</td></tr></table></td></tr>
<tr><td><font color=red>fedex_plus errors</font></td></tr><tr><td><table  width=100%>
<tr><th>Line</th><th>Message</th><tr><td>6349</td><td>Query expression source must be an aggregate.</td></tr>
<tr><td>6364</td><td>Query expression source must be an aggregate.</td></tr></table></td></tr>
</table></td></tr>
</table>
