### Intro.
Inspired by this tutorial: https://www.youtube.com/watch?v=Vt-_Htl-R90

### Cookbook for adding HDRI background

* Enter shading tab
* Switch from object to world shading. Material output node is by default present.
* Add background shader. Connect `Background` from Background shader to `Surface` from World Output node.
* Add Environment texture node. Import desired HDRI image. Connect `Color` from Environment texture node with `Color` from Background shader.

### Additional modifications of HDRI image

* Add texture coordinate node and mapping node.
* Connect `generated` from Texture coordinate node to `vector` from mapping node.
* Connect `vector` from mapping node to `vector` from Environment texture node.

### Cool effect using scaling in mapping node.
* Set scale of X, Y OR Z to 0.0

### Results

Simple Scene:

[blend](https://github.com/lorentzo/Animation/blob/master/resources/wiki/light/hdri_simple/simple.blend)

Evee.
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/light/hdri_simple/simple.png)

Cycles.
![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/light/hdri_simple/simple_cycles.png)

Complex Scene (Cycles)

[blend](https://github.com/lorentzo/Animation/blob/master/resources/wiki/light/hdri_env/hdri_env.blend)

![](https://github.com/lorentzo/Animation/blob/master/resources/wiki/light/hdri_env/env.png)