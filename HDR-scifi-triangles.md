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
  * Using HDRI light but black background (world shader Blender)
* Camera.
  * Orientating towards most light-emitting part of the HDRI.
* Rendering via Blender EEVEE.
  * Rendering options: bloom, screen-space reflections.

## Scene
