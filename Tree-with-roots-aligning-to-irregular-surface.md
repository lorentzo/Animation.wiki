Inspiration: https://www.blendernation.com/2019/10/08/adding-tree-roots-in-blender-2-80/

### 1. Creating irregular sphere landscape

* CTRL + A, add ico sphere
* TAB to enter edit mode. A to select all. Right click -> subdivide
* TAB to ender object mode. Add texture -> noise -> e.g. clouds
* Add displacement modifier. Assign texture above. Configure strength.

### 2. Creating tree and roots

* Enable Sapling tree add-on
* CTRL + A add curve -> sapling tree generator. This tree will serve as roots. Rotate it 180 degrees.
* CTRL + A add curve -> sapling tree generator. This tree will represent the tree.
* Select tree, SHIFT select roots. CTRL + P to create parenting (roots are parent of tree)
* Move roots and tree above the landscape
* Select roots, add SHRINKWARP modifier
  * add landscape for target
  * Set project for mode
  * Set Z for axis
  * Check negative and uncheck positive for direction
* Move roots to the landscape. Not roots will align. If roots will not have 3D look, check on Spline in SHRINKWARP modifier.
* Select tree and roots, convert to mesh (object -> convert to mesh from curve)
* Select tree and roots and merge them in one object (CTRL + J)

### Reference image and blender file
https://github.com/lorentzo/Animation/blob/master/resources/wiki/modeling/tree/tree.blend
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/modeling/tree/reference.png)