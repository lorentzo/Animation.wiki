### Sources
* [blender guru: Introduction to Microdisplacements with Blender 2.78](https://www.youtube.com/watch?v=dRzzaRvVDng)
* [Wayward Art Company: Creating Landscapes with Blender 2.8](https://www.youtube.com/watch?v=jyvbRJJTzY4)
* [Blender Insight: Vector displacement with Blender 2.8](https://www.youtube.com/watch?v=78DiK7AqcLQ)
* [Blender Interplay: Node displacement in Blender 2.8](https://b3d.interplanety.org/en/node-displacement-in-blender-2-8/)

### Intro

Surface displacement means that actual vertices are displaced. That is, geometry is changed. That is, no fake displacements are made (e.g. fake shadows).

As to my current knowledge, surface displacement can be done:
* Using displacement modifier.
* Using materials and displacement node.

The main difference is that displacement modifier is displacing vertices of surface before rendering. While,
displacement node is shader which is called during rendering stage.

Both methods are dependent on:
* displacement map. This map can be image (often this images contain displacement in the name). Also map can be made using procedural (generative) methods such as noise.
* Surface subdivision. The surface can be subdivided:
  * enter edit mode, select all vertices, right click and subdivide
  * adding subdivision surface modifier  

### Example of surface displacement using displacement modifier

1. Create arbitary primitive. We will create two cubes and one sphere.
2. For every primitive add subdivision surface.
3. Create procedural texture. Add image texture.
4. Add displacement modifier. In displacement modifier choose texture.

**NOTE:** if image is used as texture for displacement, UV texture coordinates and UV mapping should be used. 

#### Result

Project:
https://github.com/lorentzo/Animation/blob/master/resources/wiki/materials/surface_displacement/displacement_modifier/displacement_modifier.blend

Reference:
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/materials/surface_displacement/displacement_modifier/reference.png)

### Example of surface displacement using displacement node.

To create more interesting surface we can displace actual vertices of surface when the surface is rendered.

We will use Blender nodes. First:

* Create node input->texture coordinate
* Create node texture->noise texture
* Create node vector->displacement

Then,

* Connect object coordinate from texture coordinate node with vector from noise texture
* Connect fac from noise texture node to height from displacement node
* Connect Displacement from Displacement node with Displacement of material output node

**NOTE:** not working.

This is displacing vertices while rendering.

