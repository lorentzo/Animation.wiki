From [catlike coding](https://catlikecoding.com/): 

Meshes are usually made up of triangles, which are always flat. 
* The **illusion of curvature** is added via `vertex normals`. `Normal maps` can be used to add the illusion of more surface irregularities, smaller than individual mesh triangles. 
* Beyond that, `parallax mapping` makes it possible to **fake surface displacement**. 
* But all these approaches are illusions. The most robust way to make a surface more complex is by simply using more smaller triangles. Smaller triangles means that we have more vertices, enough to describe all surface details that we want. Unfortunately, that would result in much larger meshes, requiring more storage space, CPU and GPU memory, and memory bandwidth. **Tessellation** is a way around this problem, because it allows us to generated more triangles on the GPU when needed. This means the GPU has to do more work, but we can limit that to when it's really needed.

### Blender 
* [Vertex displacement shader](https://github.com/lorentzo/Animation/wiki/Vertex-displacement-shader)