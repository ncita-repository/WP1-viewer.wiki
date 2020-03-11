# XNAT OHIF viewer feature requests/issues

* Viewer should remember if contours/segments have been imported onto a scan.
* Facility to go to a slice where a particular contour is visible. Sometimes, it's a real pain to find a small contour if it's just one on a large, 3-D scan.
* The user should be able to do a show/hide for individual contours within an RT-STRUCT not just a show/hide at the RT-STRUCT file level (which represents an ensemble of contours).
* Smart brushes should make a come back.
* Issue: 504 timeouts can happen uploading 60MB+ RTSTRUCTs
* Issue: Importing contours can block the viewer being responsive during long imports. Needs meaningful progress indicator.
* Issue: Complex contour sets have awful performance in viewer
* Viewer JSON generation should update ROI spatial data cache
* Add Volume and HU (Mean and StdDeviation) for the whole volume, i.e. all the contours drawn for a given ROI. Show this in the Stats text near the ROI surface in each slice, and if possible in the right hand side panel showing the ROI collection information (with number of contours, etc.)
* Edge detection to help drawing ROIs based on changes in HU 
* Add a Ctrl+Z option, i.e. undo last action (+1 from WashU)
* Incorporate the bidirectional tool from the OHIF core distribution. 
* Support iPads of all sizes/models (viewer currently goes off the bottom of the screen on all but 12" models)
* Improvement: Allow UI elements (tools, sidebars, etc.) to be selectively rendered on-the-fly by passing query string parameters (or values in the URL hash) in the URL used to open the viewer

