To create a familiar water environment, the decision was made to create our own water shader. This was achieved by creating a procedurally generated grid, a water material and some noise to animate the water.

## Procedural Grid Generation
For the procedurally generated plane, a grid is created which consists of square tiles. The first step in creating the grid is generating a field of vertices by a certain size. The second and final step is actually creating the mesh, which is done by creating triangles. Triangles are defined via an array of vertex indices. As each triangle has three points, three consecutive indices describe one triangle. 

Which side a triangle is visible from is determined by the orientation of its vertex indices. By default, if they are arranged in a clockwise direction the triangle is considered to be forward-facing and visible. Counter-clockwise triangles are discarded so we don't need to spend time rendering the insides of objects, which are typically not meant to be seen anyway.

![A quad made with two triangles.](https://catlikecoding.com/unity/tutorials/procedural-grid/03-quad.png)

## Perlin noise

Perlin noise is a procedural texture primitive, a type of gradient noise used by visual effects artists to increase the appearance of realism in computer graphics. Within our game the noise is used to make waves as it moves the vertices up and down.

[Improving Noise by Ken Perlin ](https://mrl.nyu.edu/~perlin/paper445.pdf)
