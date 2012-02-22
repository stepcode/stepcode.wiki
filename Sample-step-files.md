## Synthetic test files for new STEP capabilities
[CAX-IF](http://www.cax-if.org/library/index.html) (files designed and tested specifically for translator testing)

## Sites with many files, but often for older STEP schemas from SolidWorks export
[GrabCAD](http://grabcad.com/library) (requires sign-in before downloading)

## Individual files for which the AP is known

### AP203
* GrabCAD - [Motorcycle](http://grabcad.com/library/custom-naked-motorcycle), **ap203e1**, >456k entities, 43M. Not validated, but scl reads and writes without complaint.

### AP210
* [WikiSTEP examples](http://wikistep.org/index.php/AP210_Examples)

### AP214
**CAX-IF**

* [AS1-OC-214](https://github.com/mpictor/StepClassLibrary/blob/master/data/parts/as1-oc-214.stp)
  *  As of 5 Sept 2011, p21read succeeds with 0 errors, 0 warnings
* DM1-ID-214, SG1-C5-214
  *  As of 8 Sept 2011, p21read succeeds with 0 errors, 0 warnings
* S1-C5-214
  *  As of 8 Sept 2011, p21read succeeds with 0 errors, 0 warnings. When it writes the new file, it does not copy the referenced files. If the referenced files are not present, p21read complains - so it is looking for them.
* IO1-CM-214
  *  As of 8 Sept 2011, p21read succeeds with 0 errors, 0 warnings
  *  For nine entities, `Entity #nnnn skipping redefined attribute styled_item.item` is printed

**GrabCAD**

* [RC Turbine Engine](http://grabcad.com/library/turbine-rc-engine-step-file-only)
  *  As of 5 Sept 2011, p21read fails
  *  Craig Lanning checked with Express Engine - **it does not validate against ap214e3**

## IFC

As of 15 Nov 11, there don't seem to be any IFC2x4 files. The files at the following urls are 2x3, 2x2, or 2_FINAL.

* http://www.ifcwiki.org/index.php/Examples
* http://cic.nist.gov/vrml/cis/Bentley1_param.ifc