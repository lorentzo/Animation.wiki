This tutorial proved useful: https://www.youtube.com/watch?v=wB0VgyN8tOw

Steps:

* Collapse mesh object into one vertex. Select mesh in object mode (e.g. cube), enter edit mode (i.e. tab), ALT + M -> `merge collapse` (or to center or to cursor).
* Select vertex and `extrude` it with E. This creates a line. By selecting and extruding vertices create the desired shape.
* Enter object mode. Add `skin modifier`.
* Enter edit mode. Use SHIFT + Z to enter in wireframe viewport. Click C and select vertices (ENTER after selection). Use CTRL + A to `scale skin` around selected vertices. Apply modifier when satisfied.
* Enter object mode. Add a `subdivision surface modifier`. Set the desired number of subdivisions and apply when satisfied. 
* Enter object mode. Add `decimate modifier` to get random triangular surface. Apply when satisfied.
