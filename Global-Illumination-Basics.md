### Idea

Group of algorithms that take into account direct lightning (light directly from the light source)  and indirect lighting (light reflected by other surfaces). Examples:
* reflections and refractions
* shadows
* diffuse inter-reflections
* caustics

Algorithms:
* ray tracing (distributed ray tracing, cone tracing, beam tracing)
* path tracing (bidirectional path tracing, energy redistribution path tracing). Unbiased. Variant.
* photon mapping (progressive photon mapping, stochastic progressive photon mapping). Biased. Consistent.
* radiosity. Finite element method. Good for precomputations.
* metropolis light transport. Build upon bidirectional path tracing.
* ambient occlusion. Not physically correct. Good for precomputations.
* some others not so popular.

These algorithms are approximations of rendering equation.