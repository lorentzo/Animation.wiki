### Meta:

Main source: https://www.youtube.com/watch?v=4H5W6C_Mbck

Principled BSDF was created in Disney: https://disney-animation.s3.amazonaws.com/library/s2012_pbs_disney_brdf_notes_v2.pdf

IDEA: Principled BSDF should be configurable so ANY material can be created.

### Intro:

#### Fresnel

Every object has Fresnel. On some objects, the effect is more visible.

Conceptually: On the edges of the object the reflection is higher (e.g. reflection in a lake).

Fresnel is automatically calculated in Principled BSDF shader.

#### Roughness

Smooth surface reflects light mirror-like. Rough surface scatters light in different directions. 

High roughness means low fresnel. 

The specular value should not be changed. Use different roughness for creating the desired specular reflection.

#### Metalness.

Every material can be divided into metal and dielectric. 

Dielectric: 
* fabric, plastic, ceramic, paint. Everything that contains diffuse element. 
* Most of the materials are dielectric. 
* Idea is that light is reflecting and refracting on these materials.
* Doesn't contain specular tint (color of specular reflection)

Metal: 
* doesn't contains diffuse element. 
* Idea is that light reflects and absorbs on these materials.
* Contains specular color


#### Base color

Diffuse color. It can be set as RGB or imported from a map. Also called albedo or diffuse or color.

#### Subsuface scattering

Translucency. Used for fleshy like materials.

#### Anisotropy

Used for brushed metal. Requires tangent map (radial or arbitrary)

#### Sheen

Used for fabric

#### Clearcoat

With high roughness, we are losing a specular element. That means that we are losing a mirror-like reflection of objects around. 

Clearcoat is then used when high roughness is ON and we still want mirror-like reflections of other objects.

#### Transmission and IOR

Used for glass-like materials.

