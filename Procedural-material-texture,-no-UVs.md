Source: https://www.youtube.com/watch?v=66lvjTVu06c&list=PL3UWN2F2M2C8-zUjbFlbgtWPQa0NXBsp0&index=9

### Idea
To avoid the lack of UVs on the object, we can use **procedural textures (materials)** or **semi-procedural materials**.

The **procedural textures** (materials) are image independent and depend only on:
* generated noise values which are then used as inputs to BRDF shaders
* Object 3D position coordinates.

**Semi-procedural materials** are image dependent but also use object 3D position coordinates. We can use this to create seamless texture.

### Example of procedural texture generation

After the creation of the object. We can add material which is by default `Principled BSDF node`. This BSDF is capable of modeling almost any kind of material. Output of Principled BSDF is used as input to surface in `Material output node`.

To configure the material enter **Shading workspace**.

In this case, we want to create a metal-like surface. Thus, we first need to set a `metallic parameter` to 1.0. Metallic surfaces are very dependent on `roughness` and `normals`.

To create procedural `roughness`, which is varying on objects' position we should first add `texture coordinate node`. Later we will use `object coordinates` as texture coordinates. We will then add `noise texture node` which is used for generating noise value. For optimization of generated noise we will create `color ramp node`. These nodes should be connected as follows:
* texture coordinate (object) -> Noise texture (vector)
* Noise texture (color) -> Color ramp (Fac)
* Color ramp (color) -> Principled BRDF (roughness)

To create procedural `normal`, which is varying on objects' position we should first add `texture coordinate node`. Later we will use `object coordinates` as texture coordinates. We will then add `noise texture node` which is used for generating noise value. Then, we should add `Bump node` which is perturbing the normals. These nodes should be connected as follows:
* texture coordinate (object) -> Noise texture (vector)
* Noise texture (color) -> Bump (height)
* Bump (Normal) -> Principled BRDF (Normal)

Nodes:
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/materials/procedural_texture/procedural_texture_nodes.png)

Result:
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/materials/procedural_texture/reference.png)

**NOTE:** when scaling the object, the details of texture are also scaled. To avoid this set current scale to (1.0, 1.0, 1.0) by selecting object and CTRL + A (for opening apply menu) and select scale.
