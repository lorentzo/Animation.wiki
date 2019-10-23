To create more interesting surface we can displace actual vertices of surface when the surface is rendered.

We will use Blender nodes. First:

* Create node input->texture coordinate
* Create node texture->noise texture
* Create node vector->displacement

Then,

* Connect object coordinate from texture coordinate node with vector from noise texture
* Connect fac from noise texture node to height from displacement node
* Connect Displacement from Displacement node with Displacement of material output node

This is displacing vertices while rendering.

