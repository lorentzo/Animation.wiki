## Intro
* Expanding this: https://github.com/lorentzo/Animation/wiki/HDR-scifi-triangles
* Idea: use particle system where particles are glass triangles.

## Development
* Geometry:
  * Model one triangle (extrude triangle) which is a base for a particle.
  * Add mesh which is a parent for particle system (it is not rendered)
  * Add an emitter particle system
    * number, rotation, the randomness of particles
* Material:
  * Add glass BRDF to the base triangle
    * 0 roughness, IOR close to 1, gold color
* Light:
  * Use HDRI (HDRI haven) background same as in the https://github.com/lorentzo/Animation/wiki/HDR-scifi-triangles
* EEVEE renderer
  * bloom, screen-space reflections
  * render animation

## Results
Whole video: [here](https://vimeo.com/416902630) and [here](https://vimeo.com/416903327) and [here](https://vimeo.com/417752269)

Several frames:
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0006.png)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0012.png)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0016.png)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0023.png)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0045.png)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri-video/0065.png)
## Further work
* Investigate bloom
* Investigate screen space reflections
* Camera movement
* Particles fall on