date: 10.5.2020.

## Intro
Inspiration:
* Deus ex: Human Revolution
  * https://www.artofthetitle.com/title/deus-ex-human-revolution/
  * https://deusex.fandom.com/wiki/Category:Deus_Ex:_Human_Revolution_concept_art

Elements and concepts:
  * Light bloom.
  * Shades od gold in contrast with black.
  * Glass, mirror, gloss.

## Development (Blender)
* Geometry.
  * A set of triangles with random orientations placed in a coherent cluster.
* Material.
  * Adding glass, gloss and specular material randomly.
    * 0 roughness, IOR close to 1.
    * random shades of gold for color.
* Light.
  * Using only HDRI image (HDRI haven)
  * Using HDRI light but black background (world shader Blender). [Source](https://blenderartists.org/t/background-color-independant-from-environment-texture/636957/3)
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri/background-nodes.png)
* Camera.
  * Orientating towards most light-emitting part of the HDRI.
* Rendering via Blender EEVEE.
  * Rendering options: bloom ([technical](https://learnopengl.com/Advanced-Lighting/Bloom), screen-space reflections.

## Scene
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/sci-fi-triangles-hdri/final.png)

## Further work
* Realistic glass (e.g. [this](https://blenderartists.org/t/realistic-glass-in-eevee/1149937)).
* Create my own HDRI (e.g. [this](http://blog.hdrihaven.com/how-to-create-high-quality-hdri/)).
* Using Volumetric light (e.g. haze).
* Using particles, where particles are triangles.
* Using other geometry.