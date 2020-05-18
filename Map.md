## Navigation

Navigation graph on the map is created by Unity's feature NavMesh, that automatically creates a walkable area on the layer its assigned to. NavMesh allows setting up parameters to restrict the walkable area, like how close to the border of the area the agent can travel to, how steep of a slope the agent can walk up on and how big of a stair step the agent can move on.

Using a NavMesh to move the agent also includes assigning a component Nav Mesh Agent to the agent itself. Nav Mesh Agent includes multiple parameters to set values on the speed and angle of rotation.

## NavMesh
A NavMesh is a mesh with vertices that are placed on top of movable surfaces. NavMesh is then used for the navigation of the agent as walkable area. A mesh is used so that a search algorithm can be used to find a path to a target on the walkable area. The default NavMash needs to be baked before it can be used and then it needs to be updated, if the walkable area changes during gameplay. Unity supplies other components for NavMesh on their [Github](https://github.com/Unity-Technologies/NavMeshComponents). These components make it possible to change the NavMesh on runtime, like when new docks are build for the agents to walk on.

# Water

To create a familiar water environment, the decision was made to create our own water shader. This was achieved by creating a procedurally generated grid, a water material and some noise to animate the water.

## Procedural Grid Generation
For the procedurally generated plane, a grid that consists of square tiles is created. The first step in creating the grid is generating a field of vertices by a certain size. The second and final step is actually creating the mesh of triangles. Triangles are defined via an array of vertex indices. As each triangle has three points, three consecutive indices describe one triangle.

Which side a triangle is visible from is determined by the orientation of its vertex indices. By default, if they are arranged in a clockwise direction the triangle is considered to be forward-facing and visible. Counter-clockwise triangles are discarded so we don't need to spend time rendering the insides of objects, which are typically not meant to be seen anyway.

A quad made with two triangles.

![A quad made with two triangles.](https://catlikecoding.com/unity/tutorials/procedural-grid/03-quad.png)

## Perlin noise
Perlin noise is a procedural texture primitive, a type of gradient noise used by visual effects artists to increase the appearance of realism in computer graphics. Within our game the noise is used to make waves as it moves the vertices up and down.

[Improving Noise by Ken Perlin ](https://mrl.nyu.edu/~perlin/paper445.pdf)

